# Accounts and sign-in

Kanidm holds the accounts. Some services sign people in with it themselves, and oauth2-proxy does it for the ones that can't. One sign-in covers all of the services behind oauth2-proxy.

## Set up an account

The deploy creates a one-time link for each person and saves it to the vault:

```sh
op read "op://raspi/kanidm/yourusername_reset_token"
```

Open the link, and set a password or add a passkey. The link works for an hour. If it has expired, deploy again for a new one, since every deploy makes a fresh link until the person has finished.

Then sign in at `https://idm.yourdomain.com` or at any service that uses Kanidm.

## Add a person

Add an entry to `KANIDM_PERSONS` in `group_data/all.py` and deploy. The link is printed during the deploy and saved to the vault.

## Recover a lost login

Make a new link for somebody who has lost their password or passkey:

```sh
KANIDM_FORCE_RESET=bob uv run pyinfra inventory.py tasks/kanidm_oidc.py --limit raspi
```

The old password and passkeys stop working once the person completes the new setup. Separate several usernames with commas.

## Connect a service to Kanidm

1. Add the service to `KANIDM_OIDC_CLIENTS` in `group_data/all.py`. Set `disable_pkce=True` if it doesn't support PKCE.
2. Make the service's task read the secret with `vault.kanidm_oidc_secret(...)`, and turn on single sign-on only when the secret isn't empty. `tasks/secrets.py` shows this for services that take the secret from their environment, and `tasks/memos.py` for one that is set up through its API.
3. Deploy twice. The first deploy registers the service with Kanidm and saves the secret to the vault, and the second gives it to the service.

Single sign-on is optional for most services, and one that isn't in `KANIDM_OIDC_CLIENTS` runs without it. [CLAUDE.md](../CLAUDE.md) has the details of both kinds.

## Services behind oauth2-proxy

oauth2-proxy protects Pi-hole, Yarr, Syncthing, Navidrome, Gatus, raspi-dashboard, ocular and supersaw. Traefik sends a visitor who isn't signed in to Kanidm, and lets them through afterwards. The deploy sets all of this up.

A few status pages work without signing in, because Gatus checks them:

- `/api/info/version` on Pi-hole
- everything under `/rest/noauth` on Syncthing
- `/status` on ocular

### Music apps

A Subsonic app has to sign in to Navidrome through a browser window, which Flo calls "Login with IAP". Apps that only take a username and password don't work with oauth2-proxy.

Without oauth2-proxy, Navidrome does the sign-in itself. The deploy then creates its admin from the `navidrome` item in the vault, and ordinary Subsonic apps can use that login.
