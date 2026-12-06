If you're only trying smelp out on a local network, see [Trying it from another computer](Installation#trying-it-from-another-computer) instead.

Anything reachable from the internet should be behind HTTPS. With [nginx](https://nginx.org) on the same server, put this in `/etc/nginx/conf.d/smelp.conf`:

```nginx
server {
	listen 80;
	server_name smelp.example.com;

	# Attached files can be 25 MB, and Jira imports 10 MB.
	# Raise this if you raise MAX_ATTACHMENT_MB.
	client_max_body_size 30m;

	location / {
		proxy_pass http://127.0.0.1:3000;
		proxy_set_header Host $host;
		proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
		proxy_set_header X-Forwarded-Proto $scheme;
	}

	# Live updates: one long-lived stream per open tab, sent as it happens.
	location /api/live {
		proxy_pass http://127.0.0.1:3000;
		proxy_set_header Host $host;
		proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
		proxy_set_header X-Forwarded-Proto $scheme;
		proxy_http_version 1.1;
		proxy_set_header Connection "";
		proxy_buffering off;
		proxy_read_timeout 1h;
	}
}
```

Then get a certificate with [Certbot](https://certbot.eff.org). It adds HTTPS to this config and renews the certificate for you:

```sh
sudo certbot --nginx -d smelp.example.com
```

Then set these in `.env` and run `docker compose up -d`:

```sh
# Only the proxy can reach smelp now.
SMELP_PORT=127.0.0.1:3000
# Rate limits see each person's address, not the proxy's.
TRUST_PROXY=true
```

Only use `TRUST_PROXY` behind a proxy that adds to `X-Forwarded-For`, as the nginx config above does, and only when smelp can't be reached directly. Otherwise anyone can fake their address to get around sign-in rate limits.
