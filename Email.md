Email turns on when `SMTP_HOST`, `SMTP_FROM` and `APP_URL` are all set. Invites and admin-created reset links are then emailed, and sign-in gains "Forgot your password?". Without email, you copy those links and send them yourself. People can also opt in to email for their inbox notifications in their account settings; it is off by default. When public sign-up is open, new accounts get a link to confirm their email address (it works once and expires in 24 hours). Until they confirm, they can sign in and join workspaces by invite, but not create one. Accounts that join through an invite link, the first account and accounts that existed before count as confirmed, and an instance admin can mark anyone as confirmed at `/ceo`.

| Setting | What it does |
| --- | --- |
| `SMTP_HOST` | Mail server |
| `SMTP_FROM` | Sender, such as `smelp <smelp@example.com>` |
| `APP_URL` | Public address of this install, used in emailed links |
| `SMTP_PORT` | Defaults to `587` |
| `SMTP_USER`, `SMTP_PASSWORD` | Login, if the server needs one |
| `SMTP_SECURE` | `true` for TLS from the first byte. Defaults to on for port `465`. |
| `SMTP_REQUIRE_TLS` | `false` allows an unencrypted connection, for a local relay |

To check your settings, use **Send test email** at `/ceo`. Self-signed certificates on mail servers are rejected.
