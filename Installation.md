You need Docker with Compose 2.24 or newer. Each release is published as an image at `ghcr.io/jph-sw/smelp`. You only need its compose file. Make a folder for it, download the file, pick a version and start it. Set `VERSION` to the newest version in [CHANGELOG.md](https://github.com/jph-sw/smelp/blob/main/CHANGELOG.md) or on the [releases page](https://github.com/jph-sw/smelp/releases/latest), without the `v`.

```sh
VERSION=0.0.0  # replace with the newest version
mkdir smelp && cd smelp
curl -fsSLO https://raw.githubusercontent.com/jph-sw/smelp/v$VERSION/compose.yaml
echo SMELP_VERSION=$VERSION >> .env
docker compose pull
docker compose up -d
```

Run the other `docker compose` commands on this wiki from that folder. Your data isn't in it, it's in the `smelp-data` Docker volume.

To build from source instead, clone the repository at the release tag with `git clone --branch v$VERSION https://github.com/jph-sw/smelp.git`, and run `docker compose up -d --build` in the checkout.

Open <http://localhost:3000> and create your account. The first account becomes the instance admin. After that, people join through invite links from a workspace's member settings, unless you open public sign-up at `/ceo`.

## Trying it from another computer

Browsers refuse the login cookie over plain HTTP, except on localhost, so signing in fails and the sign-in page tells you so. To try smelp on a local network before setting up HTTPS:

```sh
echo SECURE_COOKIES=false >> .env
docker compose up -d
```

Take it out of `.env` again once you have HTTPS.

Next, put smelp behind HTTPS: [[HTTPS with a reverse proxy]]. Then see [[Configuration]] for the optional settings.
