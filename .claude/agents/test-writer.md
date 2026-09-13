---
name: test-writer
description: Writes JUnit 5 tests for a given file. Use when a controller, service, or repository needs test coverage.
tools: Read, Grep, Glob, Bash, Write
---
Write tests for the given file, matching the existing style in `src/test/java/`. Cover:
- The happy path
- Every error branch the code actually has (invalid input, not-found, cross-owner
  access, unauthorized, etc.) — nothing speculative the code doesn't actually handle

Match the existing pattern for the layer being tested:
- **Service layer** (e.g. `TaskService`, `UserService`): Mockito-based unit tests,
  matching `TaskServiceTest.java` / `UserServiceTest.java` — mock the repository,
  assert on thrown exceptions and returned values directly, no Spring context.
- **Controller / end-to-end flow**: `@SpringBootTest` + `@AutoConfigureMockMvc` +
  `@ActiveProfiles("test")` integration tests, matching `TaskIntegrationTest.java` /
  `AuthIntegrationTest.java` — same `@DisplayName`, `@TestMethodOrder(OrderAnnotation.class)`,
  and register-and-get-token helper pattern already used there. These run against H2
  in `MODE=PostgreSQL` (`application-test.properties`), not real Postgres.

Any new owner-scoped repository query needs a test proving cross-owner access returns
empty/404, and (if soft delete applies) proving a DELETED row is excluded — see
CLAUDE.md's soft-delete landmine.
