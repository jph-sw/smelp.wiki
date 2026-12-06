OpenID Connect providers (Google, GitLab, Authentik, Keycloak and so on) can be added next to passwords, one or several. The first one turns on when `OIDC_ISSUER_URL`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET` and `APP_URL` are all set, and the sign-in and sign-up pages then show a button. Without them, nothing changes.

| Setting | What it does |
| --- | --- |
| `OIDC_ISSUER_URL` | The provider's issuer address. smelp reads `/.well-known/openid-configuration` from it. It must be `https://`, except on this machine. |
| `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET` | The client you registered with the provider |
| `APP_URL` | Public address of this install, shared with email |
| `OIDC_BUTTON_LABEL` | Text of the button. Defaults to `Sign in with SSO`. |

Register `APP_URL/api/auth/oidc/callback` as the redirect URI with your provider. smelp asks for the `openid email profile` scopes and uses the authorization code flow with PKCE.

To offer more providers, for example Authentik for staff and Google for contributors, list their ids in `OIDC_PROVIDERS` and give each the same settings with its id in the name. Ids use `a-z`, `0-9` and `-`, and a `-` becomes `_` in the setting names. Each gets its own button, in the order listed, after the one set up with the plain `OIDC_` settings (if any).

```sh
OIDC_PROVIDERS=authentik,google
OIDC_AUTHENTIK_ISSUER_URL=https://auth.example.com/application/o/smelp/
OIDC_AUTHENTIK_CLIENT_ID=...
OIDC_AUTHENTIK_CLIENT_SECRET=...
OIDC_AUTHENTIK_BUTTON_LABEL=Sign in with Authentik
OIDC_GOOGLE_ISSUER_URL=https://accounts.google.com
OIDC_GOOGLE_CLIENT_ID=...
OIDC_GOOGLE_CLIENT_SECRET=...
```

Register `APP_URL/api/auth/oidc/<id>/callback` for each of these, like `APP_URL/api/auth/oidc/google/callback`. A button label defaults to `Sign in with` and the id. Two providers can't share an issuer; the second one stays off, and the server log says why. Existing setups with only the plain `OIDC_` settings keep working unchanged, under the id `default`.

- **Existing accounts are linked by the person, never by email.** Someone who already has an account signs in with their password, opens Account, then Single sign-on, and presses "Link" with the provider's name. They go through the provider and come back with it attached to the account they were signed in to. The provider's email doesn't have to match, and nothing is guessed from it. From then on that sign-in finds the account by the provider's own id.
- **Signing in without a link:** a person with no linked account gets a new one only if public sign-up is open at `/ceo`, or they came through an invite link, or it's the first account on a new install (which becomes the admin). The provider must report a verified email (`email_verified` set to `true`) that no account uses. In every other case, including an email that already belongs to an account, they see the same message telling them to sign in with their password and link the provider, so it never says whether an email has an account.
- **Unlinking:** the account settings show each linked provider. One can be unlinked by someone who also has a password or another linked provider. People whose account was made through the provider have none yet, and can set one there or through a password reset.
- Logins in progress are kept in memory, like the rate limits, so a restart cancels any that are half done.
- Links belong to a provider's issuer, not its id. Changing an issuer to a different provider starts fresh. Existing links to the old one stop matching, and their owners can sign in with their password and link the new provider.
