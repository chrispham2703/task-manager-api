---
name: spring-endpoint
description: Use when adding or changing a REST endpoint in this API. Enforces the controller/service/repository split, ownership scoping, and test/doc requirements.
---
# Adding an endpoint

1. **DTOs first** — request/response classes in the resource's package (e.g.
   `task/CreateTaskRequest.java`, `task/TaskResponse.java`). Never expose the JPA
   entity (`Task`, `User`) directly in a controller signature.
2. **Controller** — `@Valid @RequestBody <Request>` for input validation via Bean
   Validation annotations on the DTO. No business logic here — call the service, map
   the result to an HTTP status.
3. **Service** — cross-cutting rules and guard clauses live here (see
   `TaskService.createTask`'s DELETED-status guard for the pattern). If the operation
   touches one row by id, scope the repository call by ownerId directly — never fetch
   by id alone and compare owner afterward.
4. **Repository** — new `@Query` methods must repeat the soft-delete/active-owner
   filter by hand: `AND t.status != 'DELETED' AND t.owner.status = 'ACTIVE'` (Spring
   Data derived-query methods won't add this — see CLAUDE.md landmine).
5. **Schema changes** — new `V{n}__description.sql` in
   `src/main/resources/db/migration/`. Never edit an existing migration file that may
   already have run somewhere.
6. **Errors** — new failure cases get a typed exception + a handler in
   `GlobalExceptionHandler`, not an ad hoc try/catch in the controller.
7. **Tests** — integration test in `src/test/java/.../integration/`, following
   `TaskIntegrationTest.java`'s structure (register real users via `/api/auth/register`,
   don't fake tokens). Include a cross-owner-access case if the endpoint is
   owner-scoped. Use the `test-writer` subagent for this.
8. **Docs** — update `README.md`'s API Documentation section (request/response
   example, status codes) and add a request to `postman/Task-Manager-API.postman_collection.json`
   in the appropriate folder (plus a negative-case entry in "3. Negative Cases" if the
   endpoint can fail validation/ownership checks).
9. **Before committing** — run `code-reviewer` on the staged diff. Non-negotiable.
