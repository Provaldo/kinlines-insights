# ADR-0006 — A read-only Cloudflare token, kept in the environment

- **Status:** Proposed
- **Date:** 2026-12-28
- **Deciders:** Owner
- **Scope:** Backend + Process

## Context
The D1 HTTP API needs a Cloudflare API token. Whoever holds it can read every report (threat note TI1, TI2). The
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
  even if allowed; expect a refusal), printing only the status code. The result goes into this ADR.
- **Rotation:** on any doubt, revoke in Cloudflare and make a new one; nothing else changes.

## Consequences
- Positive: nothing secret in the repo; a leaked token can only read, and expires.
- Negative / trade-offs: a plain-text file on the owner's disk (same trust as the database copy itself, TI3).
- Follow-ups: S1 result; `config/local.env.example`; gitleaks in CI (milestone 2).
