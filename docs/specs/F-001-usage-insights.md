# F-001 — Usage insights

- **Status:** Approved (owner, 2026-12-28)
- **Milestone:** 2 (backend), 3 (React page)
- **Users:** the owner, on their own computer
- **Related:** ADR-0001…0009, [data model](../data-model.md), [threat model](../threat-model.md); Kinlines:
  usage-report-format.md, usage-api-threat-model.md (Q4, Q5, T19, T21), F-017, ADR-0024, privacy policy

## Problem / user story
As the owner, during the Kinlines friends test I want to see which features people use, which they never use,
how they rate each part and what they write, so that I can decide what to build next. The reports must stay on my
computer, and the privacy policy's promises (deleted after 6 months, deleted on request by report id) must hold for
my copy too.

## How it fits
```
Phones ──HTTPS──▶ Worker ──▶ D1 (circles-usage, EU)          unchanged, write-only for phones
                              │
                              │  D1 HTTP API, read-only token (ADR-0005, ADR-0006)
                              ▼
            owner's computer: Spring Boot import ──▶ PostgreSQL ──▶ REST API ──▶ React page
                              (validate, upsert,     (Flyway)      127.0.0.1 only (ADR-0008)
                               mirror, retention)
```

## Scope
**In:**
- **Import from D1** on request: new and changed usage reports since the last import, idempotent (ADR-0005).
- **Import from a file** in the same shape as D1 rows: for tests, the demo and an offline copy.
- **Validation** of every imported row against usage-report-format.md; rows that break it are kept as refused with a
  reason, never repaired (ADR-0007).
- **Mirror check** after each D1 import: rows no longer in D1 are deleted here.
- **Retention:** rows older than 6 months (by `received_at`) are deleted here daily and at start-up, even if
  no import runs.
- **Forget a report id:** deletes every row of that id here (the owner deletes it in D1 with `wrangler` too).
- **Excluded installs:** a list of report ids (the owner's own and test installs) left out of every insight.
  Usage reports carry no flavor, so dev builds can't be told apart otherwise.
- **Four insights** (below) as REST endpoints returning JSON.
- **Demo mode** (`demo` profile): starts with a synthetic data set and needs no token.

**Out:**
- Crash reports (F-002, milestone 4); an AI summary of comments (milestone 5, needs its own ADR and decision).
- Any write to D1 or the Worker; any hosting; accounts or login (the tool is reachable only from this computer).
- Filters by platform, version or language (later, if needed); charts (milestone 3 decides).

## The insights
"An install" is one report id. **Its latest report** is the one with the greatest `until`. Excluded installs are
left out everywhere.

1. **Weeks still active** (`GET /api/insights/activity`): for each week number *n* found in the latest reports:
   - `reached`: installs whose latest report has a week *n*;
   - `active`: of those, installs with `days > 0` in week *n*;
   - `partial`: of those, installs whose week *n* is not over yet (`of < 7`);
   - `averageDays`: the mean `days` in week *n* over `reached`.
   Weeks count from each install's own `since`, which a Reset in the app moves.
2. **Feature use** (`GET /api/insights/features`): for each key in the fixed key list (groups `tab`, `feature`,
   `setting`; `app.open` is left out, days cover it) and for each unknown key seen:
   - `installsUsed`: installs whose latest report has the key with a count > 0 (`weeks[].counts` for tabs and
     features, `settings` for settings);
   - `total`: the sum of those counts;
   - `neverUsed`: true when `installsUsed` is 0 (unknown keys are never "never used": they were seen);
   - `known`: false for keys not in the list (a newer app version).
3. **Ratings** (`GET /api/insights/ratings`):
   - for each of the 8 parts, how many latest reports say `useful`, `notSure`, `notUseful`, `notTried`, or have no
     answer;
   - **changes**: for each install with two or more reports, each pair of consecutive reports (by `until`) and each
     part answered in both, count `(part, from, to)`. Unchanged answers are counted as `from = to`.
4. **Comments** (`GET /api/insights/comments`): every report with a comment (not only the latest), newest
   `until` first, with the report id's first 8 characters, `until`, `app`, `lang`, and its `flags`. The text is
   returned as is; showing it safely is the page's job (T19).

Supporting endpoints: `POST /api/imports` (start a D1 import, ADR-0008 header), `POST /api/imports/file`
(upload a JSON file), `GET /api/imports` (past runs and their counts), `GET /api/imports/refused` (refused rows:
key and reason), `GET|POST|DELETE /api/exclusions[/{reportId}]`, `DELETE /api/reports/{reportId}` (forget).

## Data
See [data-model.md](../data-model.md). New tables only in this repo; Kinlines' D1 schema is read, never changed.

## Acceptance criteria
Each maps to one or more tests (ADR-0009). Fixtures are synthetic (ADR-0002).

**Import**
- [ ] AC1 — Given an imported data set, when the same import runs again, then no row changes and the run reports 0
  new, 0 replaced.
- [ ] AC2 — Given a stored report, when D1 has the same (`report`, `until`) with a newer `received_at`, then the
  stored row and all its weeks, counts, settings and ratings are replaced (none left over from the old one).
- [ ] AC3 — Given a row that breaks the format (each rule of ADR-0007 has its own test), when it is imported, then
  it is stored in `refused_row` with the rule's reason code, nothing else is stored for it, and the run goes on.
- [ ] AC4 — Given a report with `format` 3, when it is imported, then it is refused as `unknown_format`.
- [ ] AC5 — Given rows that arrived in the same second, when an import stops between them and runs again, then
  none is missed (overlap + keyset, ADR-0005).
- [ ] AC6 — Given local rows that are no longer in D1, when a D1 import finishes, then they are deleted here.
- [ ] AC7 — Given 10 or more stored rows, when the key list from D1 would delete more than half of them (say, a
  wrong database id), then the mirror check deletes nothing and the run is marked `mirror_skipped`.
- [ ] AC8 — Given a file import, then the same validation and upsert apply, and no mirror check runs.
- [ ] AC9 — Given D1 answers 401/403 or times out, then the run is `failed` with a reason that never contains the
  token, and nothing stored changes.
- [ ] AC9a — Every statement the D1 client can send is one of the fixed `D1Queries` constants, and each of them is
  a single `SELECT` (ADR-0006: the token itself can write, S1).

**Retention and deletion**
- [ ] AC10 — Given rows with `received_at` older than 6 months (by an injected clock), when the daily job or start-up
  runs, then they are deleted, refused rows too.
- [ ] AC11 — Given a report id with usage reports and refused rows, when it is forgotten, then no row with that id
  remains (exclusion included) and the answer says how many were deleted.

**Insights** (on one hand-written fixture with known answers)
- [ ] AC12 — Activity: `reached`, `active`, `partial`, `averageDays` per week as defined above.
- [ ] AC13 — Features: per key `installsUsed`, `total`, `neverUsed`, `known`; `app.open` absent.
- [ ] AC14 — Ratings: counts per part and rating from latest reports; "no answer" for missing parts; the change
  table from consecutive reports only.
- [ ] AC15 — Comments: all comments, newest first, flags included, text byte-for-byte as stored.
- [ ] AC16 — Excluded installs change none of the four results.

**Local only and safe**
- [ ] AC17 — A request with a `Host` other than `localhost:<port>` or `127.0.0.1:<port>` gets 403 (ADR-0008).
- [ ] AC18 — `POST`/`DELETE` requests without the `X-Insights-Request: 1` header get 403; no CORS headers are ever
  sent.
- [ ] AC19 — Errors answer with a status and a short code, never a stack trace, SQL or a comment.
- [ ] AC20 — With the `d1` profile and no token set, the app stops at start-up with a message naming the missing
  variable.
- [ ] AC21 — CI fails if a tracked file contains a UUID outside the synthetic range or a path under `data/` or
  `exports/` (ADR-0002).

## Who builds what (learning plan)
- **Claude:** Maven/Spring scaffolding, Flyway migrations, Docker Compose, CI, the D1 client, the synthetic data
  generator, the React page.
- **Owner, end to end with tests first, Claude reviewing:** **Excluded installs** (entity, Spring Data repository,
  service, controller, `@DataJpaTest` and `@WebMvcTest` tests) and **the ratings insight** (SQL, service, controller,
  integration test with Testcontainers).
- **Together (owner reviews and explains back):** the import pipeline and validation.

## Test plan
- Unit: validation rules (one test per rule), insight edge cases, retention dates with a fixed `Clock`.
- Slices: `@WebMvcTest` for controllers, `@DataJpaTest` (with Testcontainers PostgreSQL) for repositories,
  `@RestClientTest` for the D1 client.
- Integration: `@SpringBootTest` + Testcontainers: file import of the fixture → all four insights.
- Manual: first real import with the owner (counts match `wrangler d1 execute … "SELECT COUNT(*) …"`).

## Open questions
- None blocking. Charts vs tables is decided in milestone 3.
