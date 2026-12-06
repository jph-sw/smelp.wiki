You need [Bun](https://bun.com) 1.3.14.

```sh
bun install
bun run dev
```

Open <http://localhost:5173>. The API runs on port 3000 and keeps its data in `./database.sqlite`.

| Command | What it does |
| --- | --- |
| `bun run test` | Runs the API tests on a temporary database, then the web app's tests in their own process |
| `bun run chore:check` | Formats and lints with Biome |
| `bun run typecheck` | Checks types in the API and the web app |
| `bun run migrate:new <name>` | Creates a new migration in `migrations/` |
| `bun run build:web && bun run start` | Runs the production build without Docker |

Without Docker, `PORT`, `DATABASE_PATH` and `WEB_DIST` set the port, the database file and the built web app's location, and `ATTACHMENTS_PATH` the attached files' folder.

## Releasing

Below, `X.Y.Z` is the new version.

1. Set the new version in `package.json`, and move the changes under it in `CHANGELOG.md`, with the date.
2. Run `bun run test:upgrade vX.Y.Z`, using the previous release's tag. It builds that version and this one in Docker, adds data to the old one, upgrades the same volume and checks nothing was lost. Add `--bun` to run them without Docker.
3. Merge to `main`, then tag that commit:

```sh
git tag -a vX.Y.Z -m "smelp X.Y.Z"
git push origin vX.Y.Z
```

4. Pushing the tag runs the Release workflow. It publishes the image as `X.Y.Z`, `X.Y` and `latest`, creates the GitHub release with that version's section of `CHANGELOG.md` as its notes, and attaches the CLI binaries and their checksums. Run `gh run watch` and pick it to follow it until it's done. To publish an existing tag again, run `gh workflow run release.yml -f tag=vX.Y.Z`. That keeps the release's notes, replaces its binaries, and only moves `latest` when the tag is the newest release.
