# Threat model note — reading reports onto the owner's computer

- **Status:** Approved (owner, 2026-12-28)
- **Extends:** Kinlines [usage-api-threat-model](https://github.com/Provaldo/kinlines/blob/main/docs/engineering/usage-api-threat-model.md)
  (T1–T22, decisions Q1–Q6). This note covers only the new flow; nothing on the phone or the Worker changes.
- **Implements:** decision Q5 ("an insights script first … its output follows T19 and stays on the owner's
  computer").

## The new flow
```
 Cloudflare D1 ──HTTPS, read-only token──▶ Spring Boot (owner's PC) ──▶ PostgreSQL (Docker volume, owner's PC)
                                                  │
                                                  └──▶ REST API on 127.0.0.1 ──▶ browser on the same PC
```
New trust boundaries: Cloudflare ↔ the owner's PC; the API ↔ the browser (which also visits other websites).

## New assets
| Asset | Why it matters |
|---|---|
| **B1. The API token** | Reads every report in D1. Leaked = all reports readable by someone else. |
| **B2. The local copy** | The same personal data as D1 (report ids, comments), now on a laptop. |
| **B3. The promises of the privacy policy** | Deleted after 6 months; deleted on request by report id; stored in the EU. The copy must keep them. |
| **B4. The public repo** | Anyone can read it; real data committed once stays in Git history. |

## Threats and mitigations
- **TI1. Token leaks** (committed, logged, pasted, shown in an error). Kept only in an environment variable or the
  git-ignored `config/local.env` (ADR-0006); a masked `toString`; never logged, never in an error answer, never
  sent to the browser; gitleaks in CI. If it leaks: revoke it in Cloudflare, make a new one.
- **TI2. Token can do too much.** Permission **D1 Read** only, one account, an expiry date. Cloudflare scopes D1
  permissions to the account, not to one database: as long as `circles-usage` is the account's only D1 database
  this is the same. **Check S1 (2026-12-28) showed that D1 Read does not stop write statements** through the
  `/query` endpoint (a `DELETE … WHERE 0` ran, changing nothing). Accepted by the owner with safeguards
  (ADR-0006): the token stays on the PC and expires; the tool sends only a fixed set of `SELECT`s from one class,
  enforced by tests; D1 Time Travel can restore the last 30 days. A leaked token is therefore a write risk too
  (TI1: revoke at once).
- **TI3. Another program or website reaches the local API.** Spring binds to 127.0.0.1 (in Docker, the published
  port is bound to 127.0.0.1). A web page in the same browser can still send requests to localhost:
  - **DNS rebinding** (a hostile site's name made to point to 127.0.0.1, so the browser treats the API as that site):
    every request whose `Host` is not `localhost:<port>` / `127.0.0.1:<port>` gets 403.
  - **Cross-site requests** (a hostile page posts to `http://localhost:<port>/api/imports`): `POST` and `DELETE`
    need the header `X-Insights-Request: 1`; a cross-site page can only add it after a CORS preflight, and the API
    allows no other origin, so the browser never sends it. `GET`s change nothing and their answers can't be read
    cross-site (no CORS).
  - Other users or malware on the same PC are out of scope: they can read the database files anyway.
- **TI4. Stored injection through comments (T19).** The page renders comments as text (React escapes by default;
  no `dangerouslySetInnerHTML`, enforced by a lint rule); a strict Content-Security-Policy on the page; any CSV
  export prefixes cells starting with `= + - @`, tab or CR with `'`. SQL is parameterised everywhere.
- **TI5. Bad data from D1.** If the Cloudflare account were taken over (T17), D1 could hold rows the Worker never
  validated. Every row is validated again on import and refused if it breaks the format (ADR-0007). `flags` must
  come from the known list, but nothing relies on them for safety: every comment is escaped whether flagged or not
  (TI4).
- **TI6. Real data in the public repo (B4).** Synthetic data only, with report ids starting `00000000-`; the CI
  guard fails on any other UUID or on files under `data/` / `exports/`; `.gitignore` covers exports, dumps and
  `config/local.env`. Bug reports and chat use synthetic examples.
- **TI7. Personal data in logs.** No request or response bodies in logs; Hibernate SQL logging with values off;
  comments and raw rows never logged; error answers carry a short code only.
- **TI8. The copy outlives the promise (B3).** Retention job (6 months, daily and at start-up); mirror check
  removes rows deleted in D1; forget-by-id for requests. The Docker volume lives on the PC (in WSL's disk), not in
  a folder synced to a cloud drive; the PC is in the EU.
- **TI9. A wrong configuration wipes the copy.** A mirror check that would delete more than half of 10+ rows stops
  (F-001 AC7). D1 remains the source of truth; the local copy can always be rebuilt with a full import.
- **TI10. Supply chain.** Spring Boot's managed dependency versions, few extra libraries (each with an ADR),
  Dependabot for Maven, npm, Docker and Actions, pinned image tags, `npm ci` with a lockfile.
- **TI11. AI reading comments (T21), milestone 5.** Not built now. Sending comments to a third-party AI is a new
  flow the privacy policy doesn't cover: it gets its own ADR (local model vs Claude API + policy update) and the
  owner's decision first.

## Privacy policy
No change needed for milestones 1–4: the owner already reads reports "only to understand which parts of Kinlines are
useful and to fix problems"; the copy stays with the owner, in the EU, and follows the same deletion rules.
Milestone 5 with an outside AI service would need a change first (TI11).
