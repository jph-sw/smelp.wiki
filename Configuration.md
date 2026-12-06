All of these are optional. Put them in `.env`, which [`.env.example`](https://github.com/jph-sw/smelp/blob/main/.env.example) has a starting point for, and run `docker compose up -d` to apply them.

| Setting | What it does |
| --- | --- |
| `SMELP_VERSION` | The image version to run, like `0.23.0`. Defaults to `latest`, the newest release. |
| `SMELP_PORT` | Port on this machine, optionally with an address. Defaults to `3000`. |
| `SECURE_COOKIES` | `false` allows signing in over plain HTTP. |
| `TRUST_PROXY` | `true` when behind a reverse proxy. See [[HTTPS with a reverse proxy]]. |
| `MAX_ATTACHMENT_MB` | Largest file that can be attached to a work item or comment, in megabytes. Defaults to `25`. |
| `ATTACHMENTS_PATH` | Where attached files are stored. Defaults to an `attachments` folder next to the database, which is on the `smelp-data` volume in Docker. Keep it on a persistent volume. |
| `CORS_ORIGINS` | Comma-separated origins allowed to call the API from another site. The web app doesn't need this. |
| `WEBHOOK_ALLOW_PRIVATE_ADDRESSES` | `true` lets webhooks (and push notifications) send to this machine and private networks, which are refused by default so nobody can use smelp to reach inside your network. |
| `WEBHOOK_DELIVERY_RETENTION_DAYS` | How many days finished deliveries stay in a webhook's log. Defaults to `14`. |

Some features have settings of their own:

- [[Email]]
- [[Push notifications]]
- [[Sign in with OpenID Connect]]
- [[Passkeys]]
- [Copying backups to S3-compatible storage](Backup-and-restore#copy-backups-to-s3-compatible-storage)
- [[AI agents (MCP)|AI agents MCP]], which uses `APP_URL`
