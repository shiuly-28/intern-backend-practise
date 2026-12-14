# Getting Started

## Prerequisites

- Node.js 22
- pnpm 12.21.0
- Docker Engine and Docker Compose plugin
- Git
- A local PostgreSQL database and Redis instance, or the supplied Compose services

## Install

```bash
corepack enable
corepack prepare pnpm@12.21.0 --activate
pnpm install --frozen-lockfile
```

## Configure

```bash
cp .env.example .env
```

Set `DATABASE_URL` and `REDIS_URL` for your local environment. SMTP and R2 values may remain empty unless you are actively testing those integrations.

## Start local dependencies

```bash
docker compose up -d postgres redis
```

The Compose file publishes PostgreSQL and Redis to the host for local development. The included database username, password, and database name are development defaults only.

## Prepare the database

```bash
pnpm exec prisma generate
pnpm exec prisma migrate deploy
```

Check the target database in `.env` before applying migrations. Do not point a local setup at a production database.

## Start the API

```bash
pnpm dev
```

Open `http://localhost:5000/`. The root route returns a basic server status response.

## Build

```bash
pnpm build
```

## Docker note

The Compose backend service loads `.env` and connects to Redis using the Compose service hostname. For the backend container, PostgreSQL must also be addressed by its service hostname (`postgres`), not `localhost`. Set the container's `DATABASE_URL` accordingly before starting the full stack.

The Dockerfile currently runs the development command (`pnpm dev`); it should not be treated as a hardened production image.

## Troubleshooting

- **Database connection fails:** verify PostgreSQL is running and `DATABASE_URL` has the correct host, port, database, and credentials.
- **Redis connection fails:** verify Redis is running and `REDIS_URL` points to the correct host.
- **Prisma Client missing:** run `pnpm exec prisma generate`.
- **Build fails:** use the pinned Node.js/pnpm versions and install from the committed lockfile.
- **Email or image upload fails:** configure SMTP or R2 only after obtaining valid service credentials; never paste secrets into issues or pull requests.

Automated tests are not configured at present. See [Known Limitations](Known-Limitations.md).
