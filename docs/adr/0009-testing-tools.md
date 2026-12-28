# ADR-0009 — Testing tools

- **Status:** Accepted (owner, 2026-12-28)
- **Date:** 2026-12-28
- **Deciders:** Owner
- **Scope:** Backend + Process

## Context
Tests come first (Kinlines rule) and each acceptance criterion maps to a test. The insights are SQL on PostgreSQL,
so tests must run on PostgreSQL, not an imitation. The owner knows xUnit/NUnit and Moq from .NET.

## Options considered
1. **H2 in-memory database for tests**: fast, no Docker; but no `jsonb`, different `ON CONFLICT` and window
   function behaviour: tests could pass while PostgreSQL fails.
2. **Testcontainers PostgreSQL** (chosen): a real PostgreSQL in Docker per test run, started by the tests.
3. **For the D1 API: WireMock** (a fake HTTP server, one more library) or **`MockRestServiceServer`** (chosen: part
   of Spring's test support, works with `RestClient`).

## Decision
From `spring-boot-starter-test` (versions managed by Spring Boot) plus Testcontainers:
| Tool | Use | .NET counterpart |
|---|---|---|
| **JUnit 5** (Jupiter) | test runner, `@Test`, `@ParameterizedTest` | xUnit `[Fact]`, `[Theory]` |
| **AssertJ** | fluent assertions | FluentAssertions |
| **Mockito** | mocks in unit tests, `@MockitoBean` in slices | Moq |
| **`@WebMvcTest`** | controller slice: HTTP in, JSON out, services mocked | `WebApplicationFactory` with fakes |
| **`@DataJpaTest`** | repository slice against Testcontainers PostgreSQL, Flyway applied | EF Core tests on a real database |
| **`@RestClientTest`** + `MockRestServiceServer` | the D1 client: requests sent, answers parsed, errors | `HttpMessageHandler` fake |
| **`@SpringBootTest`** + **Testcontainers** (`@ServiceConnection`) | whole app: file import → insights | integration tests |
| **`Clock`** injected | retention and "now" in tests | `TimeProvider` |
- **Synthetic data:** a small hand-written fixture with known answers for each insight AC; a seeded generator
  for larger demo data. Both follow ADR-0002 (ids `00000000-…`).
- **Coverage:** JaCoCo report in CI (shown, no gate at first).
- **Web (milestone 3):** Vitest + Testing Library, decided in the web ADR.
- **CI** (GitHub Actions, `ubuntu-latest` has Docker): `./mvnw verify` (all tests incl. Testcontainers), the
  data guard and gitleaks (ADR-0002, ADR-0006), later the web build and tests. Dependabot for Maven, npm,
  Docker and Actions.

## Consequences
- Positive: tests prove behaviour on the real database; slices keep most tests fast and focused.
- Negative / trade-offs: Docker must run for the integration tests locally (Docker Desktop, WSL 2); the first run
  downloads the PostgreSQL image.
- Follow-ups: CI workflow and the first tests in milestone 2.
