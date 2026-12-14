# Development Guide

## Branch and pull request workflow

1. Sync with the latest `main`.
2. Create a focused branch for one change.
3. Keep changes small and explain the reason in the pull request.
4. Include the exact validation commands and their results.
5. Mark unrun checks **NOT TESTED**; do not imply that a build proves runtime correctness.
6. Request review before merging.

## Commands

| Command | What it does |
| --- | --- |
| `pnpm install --frozen-lockfile` | Install the locked dependency graph |
| `pnpm dev` | Run server with TypeScript watch mode |
| `pnpm build` | Compile TypeScript |
| `pnpm exec prisma generate` | Generate Prisma Client |
| `pnpm exec prisma migrate deploy` | Apply checked-in migrations to configured database |
| `pnpm swagger` | Lint OpenAPI source |
| `pnpm redocly` | Bundle OpenAPI source |
| `pnpm test` | Placeholder only; currently exits with an error |

## Code conventions

- Keep route registration in the module router and business logic in services.
- Validate external input at the request boundary.
- Return a response from every successful HTTP handler.
- Use the shared API response/error helpers consistently.
- Avoid hard-coded identities, passwords, tokens, and environment-specific values.
- Keep generated dependencies and build output out of source control.
- Add tests when introducing or changing behavior.

## Pull request checklist

- [ ] Scope is focused and backward compatibility is considered.
- [ ] No secrets or real user data are included.
- [ ] New environment variables are documented in `.env.example` and the configuration page.
- [ ] API changes are reflected in the API reference and OpenAPI document.
- [ ] Build result is recorded.
- [ ] Relevant tests are added and run, or explicitly marked **NOT TESTED**.
- [ ] Known limitations are not presented as completed features.

## Current CI note

The workflow currently runs on pushes to `main` and performs dependency installation, Prisma Client generation, and TypeScript build. It does not run a real test suite. Confirm the current workflow file before relying on this description.
