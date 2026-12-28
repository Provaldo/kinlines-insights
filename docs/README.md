# Docs

| Document | What it is |
|---|---|
| [specs/F-001-usage-insights.md](specs/F-001-usage-insights.md) | The first feature: import, insights, retention, acceptance criteria |
| [data-model.md](data-model.md) | The PostgreSQL tables |
| [threat-model.md](threat-model.md) | What the new data flow adds to the Kinlines threat model |
| [adr/](adr/) | Architecture decisions |

## Decisions
| ADR | Decision | Status |
|---|---|---|
| [0001](adr/0001-record-architecture-decisions.md) | Record architecture decisions | Proposed |
| [0002](adr/0002-public-repo-synthetic-data-only.md) | A separate public repo with synthetic data only | Proposed |
| [0003](adr/0003-java-21-spring-boot-maven.md) | Java 21, Spring Boot 4 and Maven | Proposed |
| [0004](adr/0004-postgresql-flyway-jpa.md) | PostgreSQL, Flyway, JPA for writes and SQL for insights | Proposed |
| [0005](adr/0005-idempotent-import-from-d1.md) | Idempotent import from D1, mirror check and retention | Proposed |
| [0006](adr/0006-read-only-token-in-environment.md) | A D1 Read token, kept in the environment (S1: it can still write; safeguards) | Proposed |
| [0007](adr/0007-validate-imports-refuse-dont-repair.md) | Validate every imported row: refuse, don't repair | Proposed |
| [0008](adr/0008-localhost-only-docker-compose.md) | Runs on localhost only, with Docker Compose | Proposed |
| [0009](adr/0009-testing-tools.md) | Testing tools | Proposed |

Planned: the web page (React + Vite + TypeScript, milestone 3), crash grouping (milestone 4), an AI summary of
comments: local model vs Claude API (milestone 5, owner decides), Oracle PL/SQL retention (milestone 6, optional).

## Kinlines documents this repo follows
In [Provaldo/kinlines](https://github.com/Provaldo/kinlines): `docs/engineering/usage-report-format.md`,
`crash-report-format.md`, `usage-api-threat-model.md`; `docs/product/features/F-017-usage-and-feedback.md`,
`F-025-crash-reports.md`; ADR-0024, ADR-0025, ADR-0028; `services/usage-api/`.
