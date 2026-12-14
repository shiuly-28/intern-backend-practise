# Known Limitations and Next Steps

This page records limitations visible in the current source snapshot. It is not a penetration test or runtime assessment.

## Confirmed from source

| Area | Current observation | Status |
| --- | --- | --- |
| Login | Exported controller handler does not call the auth service or send a response | **FAIL — source confirmed** |
| Registration avatar | Controller does not pass uploaded file data to registration service | **TODO — source confirmed** |
| Authentication service | Login implementation contains demonstration-user logic rather than database-backed credential verification | **TODO — source confirmed** |
| Redis startup | Redis helper exists but is not called by inspected server bootstrap | **NOT WIRED — source confirmed** |
| Redis demo handlers | Counter and likes handlers do not send responses; several others return generic messages | **FAIL — source confirmed** |
| Automated tests | `test` script is a placeholder that exits with an error | **NOT IMPLEMENTED** |
| OpenAPI | `paths` is empty | **NOT DOCUMENTED** |
| Environment validation | Environment values are not comprehensively validated at startup | **TODO** |
| Docker production mode | Dockerfile starts the development server | **NOT PRODUCTION-HARDENED** |
| Dependency hygiene | `node_modules/` is tracked in the repository tree | **TODO — cleanup needed** |

## Recommended order

1. Fix authentication safely: database lookup, password-hash verification, consistent status codes and responses, and tests.
2. Fix registration/avatar flow: validate upload constraints, pass the buffer to the service, and handle storage/database rollback.
3. Make Redis lifecycle explicit: connect before serving dependent routes, handle unavailable Redis, validate inputs, and return meaningful data.
4. Replace the placeholder test script with a test runner and unit/integration coverage.
5. Document implemented endpoints in OpenAPI and keep it synchronized with routes.
6. Validate required environment variables at startup and separate development/production configuration.
7. Stop tracking generated `node_modules/` without rewriting shared Git history.
8. Add a production Docker start target and review exposed database/cache ports.

## What has not been proven

- Application runtime behavior and end-to-end HTTP requests: **NOT TESTED**.
- PostgreSQL migration execution against a clean database: **NOT TESTED**.
- Redis, SMTP, and R2 connectivity: **NOT TESTED**.
- Production deployment security: **NOT TESTED**.
- Whether the prior security workflow failure indicates a real security issue: **NOT VERIFIED**; inspect workflow logs before drawing conclusions.

Update this page as issues are fixed and tests provide evidence. Do not remove a limitation solely because documentation changed.
