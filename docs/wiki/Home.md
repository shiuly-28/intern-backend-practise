# Rise Backend Practice — Wiki

Welcome to the project documentation. This wiki is maintained in the repository under `docs/wiki/` so that documentation changes can be reviewed in pull requests alongside code.

## Start here

- [Getting Started](Getting-Started.md) — install, configure, run, and migrate locally.
- [Architecture](Architecture.md) — application entry points, modules, and integrations.
- [Configuration](Configuration.md) — environment variables and service settings.
- [API Reference](API-Reference.md) — routes currently present in source and their known caveats.
- [Development Guide](Development.md) — scripts, workflow, and contribution expectations.
- [Known Limitations](Known-Limitations.md) — incomplete behavior and evidence-based next steps.

## Project at a glance

| Area | Current implementation |
| --- | --- |
| Runtime | Node.js + TypeScript |
| HTTP | Express 5 |
| Database | PostgreSQL through Prisma 7 |
| Cache / demos | Redis client |
| Validation | Zod |
| Image storage | Cloudflare R2-compatible S3 client + Sharp |
| Email | Nodemailer |
| API contract | OpenAPI file at `openApi/index.yaml` |

## Documentation rules

- Document behavior that is visible in the source; do not describe planned behavior as implemented.
- Mark unverified behavior **NOT TESTED** or **NOT VERIFIED**.
- Never put credentials, tokens, personal data, or production connection strings in documentation.
- Update the relevant page whenever routes, environment variables, scripts, or architecture change.

> This is a repository-hosted wiki. It is not the separately managed GitHub Wiki feature. The pages can be moved into GitHub Wiki later if the repository owner enables and requests that workflow.
