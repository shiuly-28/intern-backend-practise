# Backend Audit and Remediation Plan

## Scope and evidence

This is a static source review of the repository's `main` snapshot at commit `5ba526695f559bb9c8cf2e335e26aef8fd53bb93` (2026-12-14). It is not a penetration test. The application was not run and no live database, Redis, SMTP, or object-storage integration was exercised.

## Verified observations

| Area | Observation | Status |
| --- | --- | --- |
| Dependency hygiene | `node_modules/` is present in the tracked repository tree even though it is ignored by `.gitignore`. | PASS — observed |
| Project documentation | No root README or `.env.example` was present in the audited tree. | PASS — observed; addressed in this PR |
| Authentication controller | The exported login handler reads the request body but does not call the auth service or send a response. A separate handler exists but is not exported. | PASS — source confirmed |
| Authentication service | Login currently compares against a hard-coded demonstration user rather than querying the database and verifying a stored password hash. | PASS — source confirmed; no demo credentials reproduced |
| Registration/avatar flow | The service accepts an optional avatar buffer, but the controller calls it with only the request body. | PASS — source confirmed |
| Redis startup | A Redis connection helper exists; the inspected server bootstrap does not call it. | PASS — source confirmed |
| CI coverage | The CI workflow runs on pushes to `main` only and performs dependency install, Prisma generation, and build. It does not run on pull requests or execute tests. | PASS — workflow confirmed |
| Test command | The package test script is a placeholder that exits with an error. | PASS — package metadata confirmed |
| API contract | `openApi/index.yaml` declares an empty `paths` object. | PASS — source confirmed |
| Runtime lifecycle | Signal handlers exit with status 1 after graceful close; fatal process handlers exit with status 0. | PASS — source confirmed |
| Environment handling | The error middleware checks `process.env.node_environment`, while the environment loader reads `NODE_ENVIRONMENT`. | PASS — source confirmed |
| Docker defaults | Compose publishes database/cache ports and contains development credentials; the Dockerfile starts `pnpm dev`. | PASS — source confirmed; production suitability NOT TESTED |
| Security workflow | A prior security workflow run was marked failed, but the available job detail did not establish the cause. | NOT VERIFIED — inspect the run logs |

## Changes in this pull request

- Add a project README with local setup, scripts, and explicit test-coverage caveat.
- Add a safe `.env.example` containing variable names and local placeholders only; no secrets are included.
- Add this evidence-based audit and prioritized remediation plan.
- Extend CI to pull requests and align its Node.js major version with the existing Docker image.

## Recommended remediation sequence

1. **Repository hygiene:** stop tracking generated dependencies while retaining the lockfile. Prefer a normal cleanup commit; do not rewrite shared history.
2. **Authentication:** replace the demo login identity with database lookup and bcrypt verification; return a consistent response and cover invalid credentials, missing users, and unexpected errors with tests.
3. **Registration/avatar:** pass the validated uploaded file buffer to the service; define cleanup/rollback behavior if persistence fails after object upload.
4. **Redis:** connect during application startup or disable dependent routes when Redis is unavailable; validate route parameters and return consistent response payloads.
5. **Tests and CI:** replace the placeholder test script with a real test runner and meaningful unit/integration tests before making CI require tests.
6. **API contract:** document actual routes, schemas, authentication requirements, and error responses in OpenAPI.
7. **Runtime hardening:** validate required environment variables at startup, correct fatal exit codes, restrict CORS, and separate development from production configuration.
8. **Containers:** use a production start command and non-development configuration for production images; restrict database/cache port exposure where not required.
9. **Security workflow:** inspect the failed run's logs before drawing conclusions. A failed workflow alone does not prove malware or compromise.

## Validation

- Static source review: completed for the files listed above.
- Runtime/API tests: NOT TESTED.
- Database/Redis/SMTP/R2 integration: NOT TESTED.
- Build after changes: NOT TESTED in this environment.
- Security scan: NOT TESTED by this pull request.
