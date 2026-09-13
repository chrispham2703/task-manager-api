# CLAUDE.md

This file provides guidance to Claude Code when working with code in this repository.

## What this is

A Spring Boot 3 REST API for task management: JWT auth (access + refresh tokens),
BCrypt password hashing, role-based access control, ownership-scoped task CRUD with
soft delete, Postgres via Flyway migrations, Bucket4j rate limiting, and a
Postman/Newman collection that doubles as the CI integration suite.

Read `README.md`'s "Engineering Decisions" and "Trade-offs & Known Limitations"
tables before proposing a design change — most non-obvious choices in this codebase
(UUID PKs, 404-not-403, in-memory rate limiting, no token revocation) are already
explained and justified there. Don't re-litigate a documented trade-off without
reading why it was made first.

## Commands

```bash
./mvnw spring-boot:run          # run locally (needs Postgres — see docker-compose.yml)
./mvnw test                     # unit + integration tests (H2, MODE=PostgreSQL)
./mvnw clean verify             # same, plus JaCoCo coverage at target/site/jacoco/index.html

docker compose up -d --build    # full stack: Postgres :5433, app :8080
docker compose down -v          # tear down, wipe volumes (CI does this between runs)

npx newman run postman/Task-Manager-API.postman_collection.json \
  -e postman/Task-Manager-API.postman_environment.json --delay-request 200
```

Config comes from `.env` vars listed in `.env.example`, or from
`src/main/resources/application.properties` (copy from `application.properties.example`
— both are gitignored, never commit real secrets into either).

## Structure

Packages: `task/`, `user/`, `security/`, `common/`, `config/`. Within `task/` and
`user/`: **Controller → Service → Repository**, with request/response DTOs
(`CreateTaskRequest`, `TaskResponse`, etc.) — controllers and callers never see the
JPA entity (`Task`, `User`) directly.

**Ownership is enforced by scoping the repository query itself**, not by
fetch-then-compare in the service. `TaskService.getTaskById` /  `updateTask` /
`deleteTask` all call `TaskRepository.findByIdAndOwnerId(taskId, ownerId)` — a
cross-owner request simply doesn't match the query and falls through to
`ResourceNotFoundException` → 404. Follow this pattern for any new
owner-scoped lookup; don't add a manual `if (!task.getOwner().equals(owner)) throw ...`
check after an unscoped fetch.

Errors funnel through `GlobalExceptionHandler` (`common/exception/`) into a single
`ErrorResponse` shape. New failure cases should get a typed exception + handler there,
not an ad hoc try/catch + manual `ResponseEntity` in a controller.

Auth: `AuthController` (`/api/auth/**`, public) issues both tokens on
register/login/refresh via `JwtUtil`. `JwtAuthFilter` validates the access token on
every other `/api/**` request; `SecurityConfig` wires it in ahead of
`UsernamePasswordAuthenticationFilter` and returns 401/403 via custom
`authenticationEntryPoint`/`accessDeniedHandler`, not Spring's defaults.

## Landmines

- **Soft delete is hand-rolled per query.** Every `@Query` in `TaskRepository`
  explicitly adds `t.status != 'DELETED'` and `t.owner.status = 'ACTIVE'`. Spring Data
  derived-query methods (`findBy...`) won't add these filters — any new query method
  must repeat both conditions by hand or it will leak soft-deleted tasks / tasks
  belonging to deleted users.
- **Postman `baseUrl` must be `http://localhost:8080`, never `http://app:8080`.**
  `http://app:8080` is the Docker Compose *internal* network hostname — it only
  resolves for a request issued from inside that network (e.g. `docker compose exec`).
  Newman in CI runs on the bare GitHub Actions runner, and a human running Postman
  Desktop locally runs on the host too — both need `localhost`. This exact mismatch is
  what had the CI badge red until 2026-09-14; see `docs/AI_WORKFLOW.md` Entry 1.
- **Postman test scripts read `pm.environment.get('emailA')` directly** to assert
  against the response body — so a templated value like `usera-{{$timestamp}}@example.com`
  breaks those assertions (the script gets the raw unresolved template string, not the
  interpolated one used in the actual request). Static emails work today only because
  `docker compose down -v` wipes the DB before every CI run; don't reintroduce
  per-run-unique emails without also fixing the test scripts to read the resolved
  value (e.g. via a pre-request script that sets a resolved variable, or by asserting
  against a stored value from the response instead of re-deriving it from the raw env var).
- **Rate limiting is in-process** (`RateLimitConfig`'s `ConcurrentHashMap` of Bucket4j
  buckets) — resets on restart, doesn't share state across multiple instances. This is
  a documented trade-off (`README.md`), not a bug — don't "fix" it by swapping in Redis
  without discussing that scope first.
- **Unit tests run against H2 in `MODE=PostgreSQL`** (`application-test.properties`),
  with Flyway disabled and `ddl-auto=create-drop`. Postgres-specific behavior
  (`gen_random_uuid()`, partial/expression indexes) is exercised only by the Newman run
  against real Postgres — a green `./mvnw test` does not prove a migration is correct
  against real Postgres.
- **OWASP `dependency-check` needs an NVD API key to actually scan anything** —
  without an `NVD_API_KEY` repo secret it fails to download CVE data and the step is
  `continue-on-error: true` (a no-op, not a real scan). Raising `-DfailBuildOnCVSS`
  does nothing for this failure mode — that flag only matters once a scan has
  successfully run. See `docs/AI_WORKFLOW.md` Entry 3.
- **`RegisterRequest`/login normalize email via `.trim().toLowerCase()`** in
  `UserService.register` — the unique index is also on `lower(email)` (see
  `V1__create_users.sql`). Any new user-lookup path must normalize the same way or it
  will silently miss existing users.

## Workflow

Start a new branch per logical unit of work; check `git branch --show-current` before
starting something new rather than stacking unrelated changes onto whatever's checked
out. Run `code-reviewer` (`.claude/agents/code-reviewer.md`) on the diff before any
commit — non-negotiable, not just a suggestion.
