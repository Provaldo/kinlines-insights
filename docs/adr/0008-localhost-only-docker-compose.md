# ADR-0008 — Runs on localhost only, with Docker Compose

- **Status:** Accepted (owner, 2026-12-28)
- **Date:** 2026-12-28
- **Deciders:** Owner
- **Scope:** Backend + Process

## Context
The insights must stay on the owner's computer (Kinlines Q5). The tool has no login. Websites open in the same
browser can still send requests to `localhost` (threat note TI3). The demo must start with one command for anyone
who clones the repo.

## Options considered
1. **Hosted somewhere with a login** (Spring Security, OAuth): against Q5, and more to secure.
2. **Local only, no login, guarded against the browser** (chosen).
3. **Local with Spring Security** (form login): protects against other users of the PC, which is out of scope, and
   adds a large topic before the basics are in place. Can come later as its own ADR.

## Decision
**Option 2.**
- **Docker Compose** (`compose.yaml`): `db` (PostgreSQL, pinned image, named volume) and `app` (the Spring Boot
  jar, which also serves the built React page from `/`, so page and API share one origin and need no CORS).
  Published ports are bound to the loopback address only: `127.0.0.1:8080:8080` and `127.0.0.1:5432:5432`. Run
  outside Docker (from the IDE), Spring binds `server.address=127.0.0.1`.
- **Profiles** (≈ `ASPNETCORE_ENVIRONMENT` + `appsettings.{Environment}.json`): `demo` (default in Compose: loads the
  synthetic data set, no token), `d1` (real imports, needs ADR-0006's variables), `test`.
- **A servlet filter** (≈ ASP.NET Core middleware) on every request:
  - `Host` must be `localhost:<port>` or `127.0.0.1:<port>`, else 403 (DNS rebinding);
  - `POST`, `PUT`, `DELETE` need `X-Insights-Request: 1`, else 403 (a cross-site page can't send it without a
    CORS preflight, and no CORS is configured, so the browser refuses).
- **Errors:** a `@RestControllerAdvice` (≈ exception-handling middleware / `ProblemDetails`) answers with a status
  and a short code; `server.error.include-stacktrace=never`, `include-message=never`.
- **Actuator:** only `health` exposed.
- **Database password:** from `config/local.env` for real use; a fixed demo password in the demo Compose file is
  fine because the port is loopback-only and the data synthetic.

## Consequences
- Positive: one command for the demo; no account system to secure; the browser attacks that matter are blocked.
- Negative / trade-offs: no protection against other software running as the owner (out of scope, TI3); Docker
  Desktop (WSL 2) must be installed and running.
- Follow-ups: Dockerfile (multi-stage: Maven build, then a JRE-only image), `compose.yaml`; Kubernetes manifests are
  not planned (a local tool), mentioned in the README as a possible extension.
