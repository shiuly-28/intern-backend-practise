# Rise Backend Practice

A TypeScript REST API practice project built with **Express 5**, **Prisma 7**, **PostgreSQL**, **Redis**, and **pnpm**.

> **Project status:** active practice code, not production-ready. Some authentication and Redis demo handlers are incomplete. Automated tests are not configured yet. See [Known limitations](docs/wiki/Known-Limitations.md) before relying on any endpoint.

## Technology

- Node.js 22 (matches the repository Docker image)
- pnpm 12.21.0
- TypeScript 7
- Express 5
- Prisma 7 with PostgreSQL
- Redis 7 (Docker Compose)
- Zod validation
- Cloudflare R2-compatible object storage and Nodemailer integrations

## Quick start

### 1. Requirements

Install Node.js 22, pnpm 12.21.0, and Docker with the Compose plugin. PostgreSQL and Redis can run locally or through Docker Compose.

### 2. Install dependencies

```bash
corepack enable
corepack prepare pnpm@12.21.0 --activate
pnpm install --frozen-lockfile
```

### 3. Configure environment

```bash
cp .env.example .env
```

Edit `.env` for your local services. The example contains development placeholders only. Never commit real passwords, tokens, private URLs, or production credentials.

### 4. Start PostgreSQL and Redis

```bash
docker compose up -d postgres redis
```

The Compose file exposes PostgreSQL on `localhost:5432` and Redis on `localhost:6379` for local development. Its database credentials are development defaults; do not reuse them in production.

### 5. Generate Prisma Client

```bash
pnpm exec prisma generate
```

For a local database that needs the checked-in migrations applied:

```bash
pnpm exec prisma migrate deploy
```

Confirm `DATABASE_URL` points to the intended local database before running migrations.

### 6. Run the development server

```bash
pnpm dev
```

The default application port is `5000`. The root route is `GET http://localhost:5000/`.

## Available scripts

| Command | Purpose |
| --- | --- |
| `pnpm dev` | Start the TypeScript server with watch mode |
| `pnpm build` | Compile TypeScript using `tsc` |
| `pnpm swagger` | Lint `openApi/index.yaml` |
| `pnpm redocly` | Bundle the OpenAPI document into `swagger.yaml` |
| `pnpm test` | **Not implemented** — current placeholder exits with an error |

A successful TypeScript build is not evidence that HTTP routes, database access, Redis, SMTP, or R2 work at runtime.

## API overview

The application mounts module routes below `/api/v1`.

| Route | Purpose | Current status |
| --- | --- | --- |
| `GET /` | Basic server response | Implemented |
| `POST /api/v1/auth/register` | Registration with request validation and optional avatar upload middleware | Partial; avatar is not passed to the service |
| `POST /api/v1/auth/login` | Login | Incomplete; current controller does not send a response |
| `/api/v1/redis-demo/*` | Redis learning/demo endpoints | Experimental; some handlers do not send responses |

See the [API reference](docs/wiki/API-Reference.md) for the route inventory and limitations. Do not treat demo endpoints as stable production APIs.

## Documentation

- [Wiki home](docs/wiki/Home.md)
- [Getting started](docs/wiki/Getting-Started.md)
- [Architecture](docs/wiki/Architecture.md)
- [Configuration reference](docs/wiki/Configuration.md)
- [API reference](docs/wiki/API-Reference.md)
- [Development guide](docs/wiki/Development.md)
- [Known limitations and roadmap](docs/wiki/Known-Limitations.md)

## Contributing

1. Open an issue to discuss substantial changes.
2. Create a focused branch from the latest `main`.
3. Explain behavior changes and configuration requirements in the pull request.
4. Include build and test evidence. If a check was not run, label it **NOT TESTED**.
5. Never include secrets, real user data, or unrelated generated files.

## License

The package metadata currently declares `ISC`, but a repository-level license file was not present in the audited tree. Check with the repository owner before redistributing this project or assuming the package metadata settles repository-wide licensing.
