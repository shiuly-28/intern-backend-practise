# API Reference

## Base URL

Local development default: `http://localhost:5000`

Feature routers are mounted under `/api/v1`.

## Root

### `GET /`

Returns a basic server status payload. This is a liveness-style response only; it does not prove that PostgreSQL, Redis, SMTP, or R2 are ready.

## Authentication

### `POST /api/v1/auth/register`

Route middleware:
1. Accepts one upload field named `avatar`.
2. Validates the request body with the Zod user-creation schema.
3. Calls the registration controller.

The current controller calls the service with `req.body` only. It does not forward `req.file` or its buffer. Avatar persistence through registration is therefore **NOT IMPLEMENTED / NOT VERIFIED**.

The request schema currently expects `name`, `email`, and `password`; password minimum length is six characters. This reflects the current source, not a recommended production password policy.

### `POST /api/v1/auth/login`

The route exists, but the currently exported controller handler only reads `email` and `password`. It does not invoke the login service or send an HTTP response. Treat this endpoint as **BROKEN / NOT READY** until fixed and covered by tests.

## Redis demonstration routes

The router is mounted at `/api/v1/redis-demo`. The source includes examples for keys, TTL, counters, hashes, logs, sets, and list operations.

| Method | Path | Purpose | Source caveat |
| --- | --- | --- | --- |
| POST | `/set` | Store a JSON value | Response does not return stored value |
| GET | `/get/:key` | Read a key | Response does not return retrieved value |
| POST | `/set-ttl` | Store a key with expiry | TTL response text is fixed |
| GET | `/ttl/:key` | Read remaining TTL | Response does not return TTL value |
| POST | `/views/:page` | Increment page counter | **No response is sent** |
| POST | `/user-hash` | Store user hash | Demo data; response contains hash |
| GET | `/user-hash/:userId` | Read user hash | Returns 404 when empty |
| POST | `/logs` | Add activity log | Response does not return log list |
| POST | `/likes/:postId` | Add user to likes set | **No response is sent** |
| DELETE | `/delete/:key` | Delete a key | Response does not report delete count |
| POST | `/students/left` | Push item to list head | Returns generic confirmation |
| POST | `/students/right` | Push item to list tail | Returns list length |
| GET | `/students` | Read list | Returns list |
| DELETE | `/students/left` | Pop list head | Returns removed item |
| DELETE | `/students/right` | Pop list tail | Returns removed item |
| DELETE | `/students/remove` | Remove matching list entries | Returns removed count |

These are learning/demo routes, not a stable public API. Redis connection initialization is not currently wired into the inspected server bootstrap. Runtime availability is **NOT TESTED**.

## OpenAPI

The current `openApi/index.yaml` contains an empty `paths` object. The route inventory above is derived from source code; it is not yet a complete machine-readable OpenAPI contract.

## Testing status

Automated tests are not configured. Do not rely on the route inventory as proof of successful requests. Verify each endpoint after the relevant controller/service behavior is fixed.
