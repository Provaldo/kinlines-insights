# ADR-0005 — Idempotent import from D1, mirror check and retention

- **Status:** Accepted (owner, 2026-12-28)
- **Date:** 2026-12-28
- **Deciders:** Owner
- **Scope:** Backend + Data

## Context
Reports reach D1 through the Kinlines Worker, which must stay exactly as it is (write-only, free). The tool needs a
copy that is complete, never duplicated, and follows the privacy policy: deleted after 6 months and on request.
Facts from the Worker (`services/usage-api/src/store.ts`): a usage report's key is (`report`, `until`); a resend
**replaces** the row and sets a new `received_at` (UTC text, `YYYY-MM-DD HH:MM:SS`, one-second resolution); crash
reports are always new rows with an `id`; a daily job deletes rows older than 6 months.

## Options considered
1. **Full copy each time** (read everything, replace the local copy): simplest; but it can't tell what changed,
   and a bad read empties the copy.
2. **Incremental by `received_at`, upsert by key, then a mirror check** (chosen): reads only what is new or
   resent, can run any number of times with the same result, and still notices deletions.
3. **Change feed / push from the Worker**: would change the Worker; D1 has no change feed.

## Decision
**Option 2.** One import run:
1. **Read new rows** through the D1 HTTP API (`POST /accounts/{account}/d1/database/{database}/query`, a fixed
   `SELECT` with bound parameters), from `watermark − 10 minutes`, in pages of 500 ordered by
   (`received_at`, `report`, `until`) with **keyset pagination** (`WHERE (received_at, report, until) > (?, ?, ?)`),
   not `OFFSET`, so rows arriving meanwhile don't shift the pages. The 10-minute overlap catches rows that
   arrived in the same second as the last one read; reading a row twice is harmless.
2. **Validate** each row (ADR-0007); refused rows go to `refused_row`.
3. **Upsert** by key in one transaction per page: not stored → add; stored with the same `received_at` and `raw`
   → unchanged; otherwise → replace (children deleted and re-added). Running the same import twice gives the
   same database (**idempotent**).
4. **Advance the watermark** to the greatest `received_at` read, only when the page is committed.
5. **Mirror check:** read the list of keys still in D1 (`SELECT report, until FROM reports`; a few hundred rows)
   and delete local rows not in it. This applies the Worker's 6-month deletion and any deletion the owner did on
   request. Safety stop: if it would delete more than half of 10 or more rows, it deletes nothing and marks the
   run `mirror_skipped` (a wrong database id must not empty the copy).
- **File import** (`POST /api/imports/file`): a JSON file `{"reports": [...], "crash_reports": [...]}` whose rows
  have D1's column names (`report`, `until`, `body`, `flags`, `received_at`, …), the shape
  `wrangler d1 execute … --json` returns. Steps 2–3 only: no watermark, no mirror check.
- **Retention:** a scheduled job (Spring `@Scheduled`, daily, and once at start-up) deletes rows whose
  `received_at` is older than 6 months, with an injected `Clock` for tests. It works without D1 and without imports.
- **Forget a report id:** deletes its rows here; the owner deletes it in D1 with `wrangler` (the tool never writes to D1, ADR-0006).
- **One run at a time:** a second import while one is running gets `409 Conflict`.
- **HTTP client:** Spring's `RestClient`, timeouts set (connect 5 s, read 30 s), no retries inside a run (the next
  run catches up).

## Consequences
- Positive: safe to run any time; nothing duplicated or missed; deletions in D1 reach the copy; interview topics
  (idempotency, keyset pagination, transactions, watermarks) shown in a few hundred lines.
- Negative / trade-offs: the mirror check reads all keys each run (fine below tens of thousands of rows); crash
  reports follow the same pattern in milestone 4 with `id` as the key.
- Follow-ups: the D1 client, the import service and the scheduled retention in milestone 2.
