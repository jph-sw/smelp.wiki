Your data is a SQLite database, which includes photos, and a folder of attached files (`/data/attachments`), both on the `smelp-data` Docker volume.

smelp backs itself up every day at 03:00 UTC and keeps the newest 7 scheduled backups, removing older ones only after a new backup succeeds. An instance admin can change this on the instance admin page (`/ceo`): off, every hour, or every day at a chosen hour, and how many to keep. The same page shows when the last backup ran and whether it worked, and a failed backup is also logged. Scheduled backups are named `smelp-scheduled-<time>.sqlite` under `/data/backups`, on the same disk as your data, so copy them elsewhere as shown in [From the shell](#from-the-shell), or [copy them to S3-compatible storage](#copy-backups-to-s3-compatible-storage).

## From the admin page

Without shell access, an instance admin can press **Back up now** on `/ceo` and download any backup listed there. The database downloads as one `.sqlite` file, and a backup's attached files as a `.tar` you unpack beside it, which recreates its `.attachments` folder. Backing up from the page is limited to 5 times in 15 minutes.

## Copy backups to S3-compatible storage

To survive losing the server, smelp can upload every backup, scheduled or taken on `/ceo`, to a bucket on any S3-compatible service: AWS S3, Backblaze B2, Cloudflare R2, MinIO and so on. Fill in the endpoint, bucket, optional region and folder, and an access key under **Copy to S3-compatible storage** on `/ceo`, then press **Test connection**, which writes, lists and deletes a small file. The keys are never shown again, only whether they're set. Or set them on the server, which takes over from the page:

| Variable | What it is |
| --- | --- |
| `BACKUP_S3_BUCKET` | The bucket. Setting it turns copying on. |
| `BACKUP_S3_ENDPOINT` | The service's address, like `https://<account>.r2.cloudflarestorage.com`. Leave it unset for AWS. |
| `BACKUP_S3_REGION` | The bucket's region, for services that need one. |
| `BACKUP_S3_PREFIX` | A folder in the bucket, like `smelp/`. |
| `BACKUP_S3_ACCESS_KEY_ID`, `BACKUP_S3_SECRET_ACCESS_KEY` | The key. It needs to put, list and delete objects. |

Each backup uploads as its `.sqlite` file, and its attached files as the same `.attachments.tar` the page downloads. Copies of scheduled backups are pruned to the same number to keep, and copies of backups taken by hand stay until you delete them. The page shows when the last copy was made and whether it worked, and a failed copy is also logged. To restore from a copy, download it next to the database and follow [Restore](#restore) below. Backups taken with `bun run backup` aren't uploaded.

## From the shell

To take one from the shell, which is also safe while smelp is running:

```sh
docker compose exec smelp bun run backup
```

It prints the backup's path, under `/data/backups`. If anything is attached, the files are saved in a folder beside it with the same name plus `.attachments`. **That's on the same disk as your data, so copy both somewhere else:**

```sh
docker compose cp smelp:/data/backups/smelp-2026-01-31T03-00-00-000Z.sqlite .
docker compose cp smelp:/data/backups/smelp-2026-01-31T03-00-00-000Z.sqlite.attachments .
```

Keep backups private, because they contain password hashes and two-factor secrets. Backups you take by hand are never removed automatically. Don't copy the database file directly while smelp is running, because the copy can be damaged.

## Restore

Stop smelp, restore, then start it again:

```sh
docker compose stop
docker compose run --rm smelp bun run restore /data/backups/smelp-2026-01-31T03-00-00-000Z.sqlite
docker compose start
```

If the backup is outside the container, such as on a new server, put it on the volume first:

```sh
docker compose run --rm -T smelp sh -c 'cat > /data/incoming.sqlite' < smelp-2026-01-31T03-00-00-000Z.sqlite
tar -C smelp-2026-01-31T03-00-00-000Z.sqlite.attachments -c . | docker compose run --rm -T smelp sh -c 'mkdir /data/incoming.sqlite.attachments && tar -x -C /data/incoming.sqlite.attachments'
docker compose run --rm smelp bun run restore /data/incoming.sqlite
docker compose up -d
```

If the backup has a `.attachments` folder beside it, restore brings those files back too. Backups from before attachments existed have none, so your current files, which that backup no longer refers to, are set aside in the same `.before-restore-…` folder rather than deleted. If you move a backup, move the folder with it, and restore warns if it's missing.

Your current database is set aside in `/data/backups`, and your current attached files in a hidden `.before-restore-…` folder inside the attachments folder, not deleted. Because that folder is used for the swap, `ATTACHMENTS_PATH` can safely be a mount point of its own. If any step fails, the restore is undone and says so. Files that no backup or row refers to are removed on start, once they're an hour old, so the set-aside folder is left alone but stray files from a crash are cleaned up. Restore refuses damaged files, and backups from a newer version of smelp. An older backup is fine, because it's brought up to date when smelp starts. If smelp crashed, restore waits 30 seconds after the crash before it will run.
