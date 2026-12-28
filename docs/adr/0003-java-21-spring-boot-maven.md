# ADR-0003 — Java 21, Spring Boot 4 and Maven

- **Status:** Accepted (owner, 2026-12-28)
- **Date:** 2026-12-28
- **Deciders:** Owner
- **Scope:** Backend

## Context
The backend must show the stack the owner applies for (Java, Spring Boot, REST, SQL) and must be explainable by an
owner whose backend background is C#/.NET. Java 21 (OpenJDK 21.0.10) is installed.

## Options considered
1. **Spring Boot 3.5**: most tutorials and interview material; but its free support has ended (end of
   June 2026, to be confirmed when scaffolding).
2. **Spring Boot 4.x** (chosen): current line (Spring Framework 7, Jakarta EE 11, Java 17+). For what this tool
   uses (web, JPA, Flyway, tests) the code is almost the same as 3.x.
3. **Build tool: Gradle**: shorter build files, but a Groovy/Kotlin script is one more language to learn.
4. **Build tool: Maven** (chosen): a declarative `pom.xml`, the default in most enterprise Java teams, close to a
   `.csproj` with `PackageReference`s.

## Decision
- **Java 21** (LTS) and **Spring Boot 4.x**, latest patch release when scaffolding (owner, 2026-12-28). Created
  with Spring Initializr; Spring Boot's dependency management picks every library version it knows.
- **Maven** with the **Maven wrapper** (`mvnw`, `mvnw.cmd`): no Maven install, everyone uses the same version
  (like `dotnet` from `global.json`).
- **Layout:** `backend/` (Maven project), `web/` (React, milestone 3), `docs/`, `compose.yaml` at the root.
  Java package `app.kinlines.insights`, split by feature (`imports`, `insights`, `exclusions`, `retention`,
  `reports`), each with its controller, service and repository, like a .NET solution split by feature folders.
- **Starters:** `spring-boot-starter-web` (REST with Spring MVC, like ASP.NET Core MVC controllers),
  `-data-jpa` (ADR-0004), `-validation` (Bean Validation on request bodies), `-actuator` (health only, ADR-0008),
  `flyway-core` + `flyway-database-postgresql`, PostgreSQL driver; test starters in ADR-0009.
- **No Lombok:** Java records for data carriers and DTOs keep the code plain and readable in an interview.

## Consequences
- Positive: current, supported versions; one command (`./mvnw verify`) builds and tests everything.
- Negative / trade-offs: some answers online are for Spring Boot 2/3 (`javax.*` vs `jakarta.*`, older test
  annotations); differences found are noted in the code review.
- Follow-ups: scaffolding PR in milestone 2; Dependabot for Maven.
