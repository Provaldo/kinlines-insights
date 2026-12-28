# ADR-0006 — A D1 Read token, kept in the environment

- **Status:** Accepted (owner, 2026-12-28)
- **Date:** 2026-12-28
- **Deciders:** Owner
- **Scope:** Backend + Process

## Context
The D1 HTTP API needs a Cloudflare API token. Whoever holds it can read every report, and (check S1 below) also run write statements (threat note TI1, TI2). The
owner creates it; it must never appear in the repo, the logs, the browser or a chat.

## Options considered
1. **Windows user environment variables**: nothing on disk in the project; but Docker Compose and IDE run
   configurations each need them passed on.
2. **A git-ignored `config/local.env` file** (chosen, together with 1): one place, read by Docker Compose
   (`env_file`) and by IntelliJ (EnvFile or run configuration); `.gitignore` and gitleaks guard it.
3. **A secrets manager** (Windows Credential Manager, Vault): stronger, but heavy for one token on one PC.
4. **`application.yml`**: no, it is committed.

## Decision
- **The token** (created by the owner in the Cloudflare dashboard): custom token, permission **Account → D1 →
  Read**, only the owner's account, an **expiry date** (e.g. 30 June 2027), optionally the home IP. Cloudflare's D1
  permissions cover all D1 databases of the account; today that is only `circles-usage`.
- **Three variables:** `KINLINES_D1_ACCOUNT_ID`, `KINLINES_D1_DATABASE_ID`, `KINLINES_D1_TOKEN`, in
  `config/local.env` (git-ignored; `config/local.env.example` with empty values is committed). Spring Boot maps
  them to `kinlines.d1.account-id`, `…database-id`, `…token` by **relaxed binding** (like .NET's environment
  configuration provider with `__` separators), into a `@ConfigurationProperties` record (≈ `IOptions<T>`) whose
  `toString()` masks the token.
- **Only the `d1` profile** needs them; it fails at start-up if one is missing, naming the variable (F-001 AC20). The
  `demo` and `test` profiles never read them.
- **Never** in logs, error answers, the browser, test fixtures or chat; the token travels only in the
  `Authorization: Bearer` header to `api.cloudflare.com`.
- **S1, a check before the D1 client is written**: the owner runs, with the variables set, one `curl` call with
  `SELECT COUNT(*) FROM reports` (expect HTTP 200) and one with `DELETE FROM reports WHERE 0` (deletes nothing
  even if allowed; expect a refusal), printing only the status code.
- **S1 result (2026-12-28): the token is not read-only in practice.** Token permissions: only `D1: Read` on the
  owner's account (checked in the dashboard). `SELECT` → 200. `DELETE … WHERE 0` → HTTP 200, `success: true`,
  `changes: 0`: D1 ran the write statement (it matched no row, so nothing changed). So Cloudflare's D1 Read
  permission does not restrict which SQL the `/query` endpoint runs; no token can make D1 read-only.
- **Accepted risk, with safeguards** (owner, 2026-12-28, option (a) of three; the others were (b) a second, read-only
  Worker behind Cloudflare Access, which adds an internet-facing read endpoint against Kinlines T10, and (c) no
  token, only `wrangler` exports by hand, which makes every import manual):
  - the token stays only in `config/local.env` on the owner's PC, with an expiry date, and is revoked on any doubt;
  - the tool's SQL to D1 is a **fixed set of `SELECT` constants in one class** (`D1Queries`); the D1 client takes a
    query from that set, never a string, and a test fails if any of them is not a single `SELECT`;
  - a test checks that every request the D1 client sends (in `@RestClientTest`) carries one of those statements;
  - if something is ever written by mistake, **D1 Time Travel** can restore the database to any minute of the
    last 30 days (`wrangler d1 time-travel restore`).
- **Rotation:** on any doubt, revoke in Cloudflare and make a new one; nothing else changes.

## Consequences
- Positive: nothing secret in the repo; the token expires; the tool itself can only send its fixed `SELECT`s.
- Negative / trade-offs: a leaked token could change or delete D1 data, not only read it (S1); D1 Time Travel limits
  the damage to the last restore point. A plain-text file on the owner's disk (same trust as the database copy
  itself, TI3).
- Follow-ups: `config/local.env.example`; `D1Queries` and its tests; gitleaks in CI (milestone 2). Revisit option
  (b) if the tool ever runs anywhere but the owner's PC, or if Cloudflare adds a truly read-only D1 permission.
