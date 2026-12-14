# Architecture

## Request lifecycle

1. `src/server.ts` loads the Express application and environment configuration, then starts the HTTP listener.
2. `src/app.ts` configures middleware, mounts routes, and registers not-found and global error handlers.
3. `src/route.ts` mounts feature routers below `/api/v1`.
4. Feature modules handle route validation and service calls.
5. Configuration and utility modules provide access to PostgreSQL/Prisma, Redis, object storage, and email.

## Source layout

| Path | Responsibility |
| --- | --- |
| `src/server.ts` | HTTP server bootstrap and process event handlers |
| `src/app.ts` | Express app, middleware, root route, error handling |
| `src/route.ts` | API module registration |
| `src/config/` | Environment, Prisma, Redis, and R2 clients |
| `src/middleware/` | Request validation, upload, not-found, and error middleware |
| `src/modules/auth/` | Authentication routes, controller, service, validation, Redis demos |
| `src/utils/` | API response/error helpers, async wrapper, image, R2, and email helpers |
| `prisma/` | Prisma schema fragments and SQL migrations |
| `openApi/` | OpenAPI source document |
| `.github/workflows/` | GitHub Actions workflows |

## Integrations

### PostgreSQL / Prisma

Prisma schema fragments live under `prisma/`; the Prisma config points to that directory and the migrations directory. The configured datasource reads `DATABASE_URL`.

### Redis

`src/config/redis.config.ts` exports a Redis client and a `connectRedis` helper. The current server bootstrap does not call that helper, so Redis readiness during application startup is not established.

### Image storage

The R2 helper uses the S3-compatible client and Sharp to rotate, resize, convert images to WebP, and upload them. The registration controller currently does not pass the uploaded file buffer to the auth service.

### Email

The Nodemailer helper reads SMTP settings from environment configuration. Live SMTP delivery has not been validated.

## Important boundaries

This page describes source structure, not proof of working integrations. Runtime behavior, production suitability, authentication correctness, and external service connectivity require tests and deployment-specific verification.
