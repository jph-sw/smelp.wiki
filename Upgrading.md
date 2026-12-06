[[Back up|Backup and restore]], set `SMELP_VERSION` in `.env` to the new version, download that version's compose file, then pull it and restart:

```sh
VERSION=0.0.0  # replace with the version you're upgrading to
docker compose exec smelp bun run backup
curl -fsSLO https://raw.githubusercontent.com/jph-sw/smelp/v$VERSION/compose.yaml
docker compose pull
docker compose up -d
```

Read the new version's entry in [CHANGELOG.md](https://github.com/jph-sw/smelp/blob/main/CHANGELOG.md) before you upgrade. Each release is tested by upgrading a database from the release before it. You can skip versions.

If you build from source, check out the new version and build it instead of pulling:

```sh
docker compose exec smelp bun run backup
git fetch --tags
git checkout v$VERSION
docker compose up -d --build
```

Database changes run automatically when smelp starts, and they can't be undone. To go back, set the older version again, or check it out, and restore the backup you just took. `/ceo` shows which version is running.
