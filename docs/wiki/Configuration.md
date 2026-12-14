# Configuration Reference

The application loads a root `.env` file through `src/config/.env.config.ts`. Start from the committed `.env.example` and replace local placeholders with your own development settings.

| Variable | Required for | Description |
| --- | --- | --- |
| `PORT` | HTTP server | Listener port; defaults to `5000` |
| `NODE_ENVIRONMENT` | Runtime configuration | Environment label read by the env loader |
| `DATABASE_URL` | Database / Prisma | PostgreSQL connection URL |
| `REDIS_URL` | Redis features | Redis connection URL |
| `SMTP_HOST` | Email | SMTP server hostname |
| `SMTP_PORT` | Email | SMTP server port |
| `SMTP_USER` | Email | SMTP username |
| `SMTP_PASS` | Email | SMTP password |
| `SMTP_FROM` | Email | Sender identity |
| `R2_ACCOUNT_ID` | Object storage | Cloudflare account identifier |
| `R2_ACCESS_KEY_ID` | Object storage | R2 access key ID |
| `R2_SECRET_ACCESS_KEY` | Object storage | R2 secret access key |
| `R2_API_TOKEN` | Object storage | R2 API token |
| `R2_ENDPOINT` | Object storage | S3-compatible endpoint |
| `R2_BUCKET_NAME` | Object storage | Bucket name |
| `R2_PUBLIC_URL` | Public image URLs | Public base URL used when constructing image links |

## Local defaults

The example file uses a local PostgreSQL URL and local Redis URL. The Compose file defines development database credentials and service names. For the backend container, use `postgres` as the database hostname and `redis` as the Redis hostname.

## Security

- Never commit `.env`, real credentials, API tokens, private keys, or production connection strings.
- Do not use the Compose development password in production.
- Keep SMTP and R2 values blank unless those integrations are configured.
- Rotate any credential that is accidentally exposed; removing it from a later commit does not erase it from Git history.

## Configuration caveat

The environment loader casts several values to strings but does not perform comprehensive startup validation. Treat missing or malformed configuration as a potential runtime failure until validation is added and tested.
