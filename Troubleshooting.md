## Logs and health

If something goes wrong, the logs show what failed. Routine errors, like a wrong password or an expired session, aren't logged.

```sh
docker compose logs smelp
```

`/api/status` checks that the database can be read. It returns `200` when it can and `503` when it can't, and Docker uses it to mark the container unhealthy. Point an uptime monitor at it if you use one.

## If you're locked out

An instance admin can create a password reset link for anyone at `/ceo`. If you're the only admin and you've lost your password:

```sh
docker compose exec smelp bun run admin:reset-link you@example.com
```

Add what it prints to your smelp address. It works once, for 24 hours.

If you turned on two-factor authentication and lost both your authenticator and your recovery codes, an admin can reset it at `/ceo`. If you're the only admin, add `--reset-two-factor` to the command above, which turns it off for that account as well.

## Stopping and removing

`docker compose down` stops smelp and keeps your data. **`docker compose down -v` deletes the volume, and with it all your data and any backups stored there.**
