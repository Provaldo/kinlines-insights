# ADR-0002 — A separate public repo with synthetic data only

- **Status:** Accepted (owner, 2026-12-28)
- **Date:** 2026-12-28
- **Deciders:** Owner
- **Scope:** Process + Data

## Context
The tool must be public: it shows Java, Spring Boot and React work to employers. The reports it reads are
personal data (pseudonymous report ids, free-text comments; Kinlines threat model A3, A4). Anything committed to
a public repo stays in its history and forks, even after deletion.

## Options considered
1. **A folder in the Kinlines repo** (already public): one place for everything; but Java and Flutter CI mixed,
   and a reviewer has to find the Java among a Flutter app.
2. **A separate public repo, `kinlines-insights`** (chosen): a clean Java/React project that stands on its own;
   it links to Kinlines for the report formats.

## Decision
**Option 2**, MIT licence (owner, 2026-12-28). It never contains real data:
- **Synthetic only:** tests, fixtures and the demo use data generated from the Kinlines formats or written by hand.
  Synthetic report ids start with `00000000-` (e.g. `00000000-0000-4000-8000-000000000001`); a real random UUID
  starts that way about once in four billion. Comments in fixtures are invented, including the injection samples.
- **`.gitignore`:** `data/`, `exports/`, `*.export.json`, dumps, `config/local.env`, `.env`.
- **CI guard** (a short script, run on every pull request): fails if a tracked file contains a UUID not starting
  with `00000000-` (an allow-list file holds any deliberate exception, with a reason), or if any tracked path is
  under `data/` or `exports/` or ends in `.export.json`.
- **gitleaks** in CI for tokens and keys (ADR-0006).
- Bug reports, issues and chats use synthetic examples, never a real row.

## Consequences
- Positive: the repo can be shown to anyone; demo and tests run without the owner's data or token.
- Negative / trade-offs: the synthetic data must keep up with the formats (a new Kinlines format means new
  fixtures); the UUID rule could flag an unrelated UUID (the allow-list covers it).
- Follow-ups: the guard script and CI job in milestone 2; a link from the Kinlines docs (threat model Q5,
  usage-report-format "Processing").
