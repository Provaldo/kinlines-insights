# ADR-0004 — PostgreSQL, Flyway, JPA for writes and SQL for insights

- **Status:** Accepted (owner, 2026-12-28)
- **Date:** 2026-12-28
- **Deciders:** Owner
- **Scope:** Data + Backend

## Context
The tool stores a copy of the reports and answers four aggregate questions about them (F-001). The job asks for
relational databases and SQL; the owner knows Entity Framework from .NET.

## Options considered
1. **Database:** PostgreSQL (chosen: free, runs in Docker, `jsonb`, `ON CONFLICT`, widely used) · SQLite (like
   D1, but shows less) · Oracle Free (the job's "plus", but heavy for daily use: kept for the optional milestone 6
   behind a profile).
2. **Schema changes:** Flyway (chosen: plain SQL files `V1__init.sql`, `V2__…`, applied in order at start-up and
   recorded in `flyway_schema_history`) · Liquibase (XML/YAML changelogs, more to learn) · Hibernate
   `ddl-auto=update` (no reviewable history; never for real data).
3. **Storage shape:** only the JSON in a `jsonb` column (simple import, insights in JSON functions) · split
   tables plus the original JSON (chosen, data-model.md: real relational design, insights in ordinary SQL).
4. **Data access:** JPA everywhere · SQL everywhere · JPA for writes and simple reads, SQL for insights (chosen).

## Decision
- **PostgreSQL** (latest stable image, pinned tag) in Docker (ADR-0008).
- **Flyway** owns the schema; Hibernate runs with `spring.jpa.hibernate.ddl-auto=validate`, so a mismatch
  between entities and tables stops the app at start-up. The .NET comparison: like EF Core migrations, but written
  as SQL by hand instead of generated from the model.
- **JPA (Hibernate) with Spring Data repositories** for the import's writes, exclusions and runs: entities with
  `@OneToMany(cascade = ALL, orphanRemoval = true)` for a report's weeks, counts, settings and ratings. Replacing a
  report is "load it, clear its children, add the new ones" in one `@Transactional` method. Comparison:
  `JpaRepository<T, ID>` ≈ a `DbSet<T>` with ready-made queries; the persistence context ≈ the `DbContext` change
  tracker; `@Transactional` ≈ `TransactionScope` / `SaveChanges` at the end of a unit of work.
- **Insights in SQL**: each insight is one SQL query (CTEs, window functions such as `ROW_NUMBER()` to find each
  install's latest report, `GROUP BY`) run with Spring's `JdbcClient` and mapped to Java records. Comparison:
  Dapper, or EF's `FromSql`. JPQL would hide exactly the SQL the job asks for.
- **Parameters always bound** (`?` / `:name`), never string concatenation (T5, T19).
- **Open Session in View off** (`spring.jpa.open-in-view=false`): no database work during JSON rendering.

## Consequences
- Positive: real schema, real SQL, real transactions to discuss; the same database in tests (Testcontainers, ADR-0009),
  so no H2 differences.
- Negative / trade-offs: two ways to read data (JPA and SQL); the rule is "JPA to change rows, SQL to aggregate".
  Replace = delete + insert of children (fine at this size, a few hundred rows).
- Follow-ups: `V1__init.sql`, `V2__feature_keys.sql` (seed from Kinlines `UsageKey`) in milestone 2.
