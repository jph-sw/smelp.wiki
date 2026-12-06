smelp is a self-hosted alternative to Jira for small teams. You run it yourself, and all your data stays in one SQLite database on your own server. This wiki covers running and using it. The [README](https://github.com/jph-sw/smelp#readme) has the short version.

smelp is early software. Each release is a git tag, and [CHANGELOG.md](https://github.com/jph-sw/smelp/blob/main/CHANGELOG.md) lists what changed. Back up before upgrading.

## Running smelp

- [[Installation]]: start smelp with Docker Compose, or build it from source
- [[HTTPS with a reverse proxy]]: nginx and Certbot in front of smelp
- [[Configuration]]: every setting in `.env`
- [[Backup and restore]]: scheduled backups, copies to S3-compatible storage, restoring
- [[Upgrading]]: moving to a new version
- [[Troubleshooting]]: logs, health checks, getting back in when you're locked out, removing smelp

## Features that need setup

- [[Email]]: invites, password resets and notifications over SMTP
- [[Push notifications]]: browser notifications for mentions and assignments
- [[Sign in with OpenID Connect]]: Google, GitLab, Authentik, Keycloak and others
- [[Passkeys]]: sign in with a fingerprint, face, screen lock or security key

## Working with smelp

- [[Features]]: what smelp can do
- [[AI agents (MCP)|AI agents MCP]]: let Claude Code, Cursor and other MCP clients work in smelp as you
- [[Command line]]: the `smelp` command for work items and git branches

## Contributing

- [[Development]]: run smelp locally, test it and cut a release
