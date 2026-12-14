# Rise Backend Practice

A TypeScript backend practice project built with Express, Prisma, PostgreSQL, Redis, and pnpm.

## Requirements

- Node.js 22 (the Docker image currently uses Node 22)
- pnpm 12.21.0
- PostgreSQL
- Redis

## Local setup

1. Install dependencies with `pnpm install --frozen-lockfile`.
2. Copy `.env.example` to `.env` and provide local service credentials.
3. Generate the Prisma client: `pnpm exec prisma generate`.
4. Start the development server: `pnpm dev`.
5. Build TypeScript: `pnpm build`.

The application currently loads environment variables from `.env`. Never commit real credentials, API tokens, or production connection strings.

## Available scripts

| Command | Purpose |
| --- | --- |
| `pnpm dev` | Run the development server with watch mode |
| `pnpm build` | Compile TypeScript |
| `pnpm swagger` | Lint the OpenAPI document |
| `pnpm redocly` | Bundle the OpenAPI document |

The `test` script is currently a placeholder and exits with an error. Automated tests are not yet configured; do not treat a successful build as test coverage.

## Project status

This repository is under active development. Authentication, Redis demo routes, API documentation, and production configuration need further validation. See [the audit and remediation plan](docs/AUDIT-AND-REMEDIATION.md) for verified observations and suggested next steps.

## Contributing

Please open an issue before making broad or breaking changes. Keep pull requests focused, explain the reason for each change, and include test/build evidence. Do not include secrets or real user data.
