# Secrets

Passwords and tokens live in a 1Password vault called `raspi`. The deploy reads them on your computer and writes them to `/etc/secrets/` on the Pi. Settings that aren't secret, such as ports and addresses, belong in `group_data/all.py`, which is gitignored.

## Vault items

Create every item for the services you run before the first deploy. The deploy fills in the fields marked as generated, and it needs the item to exist first, even if it's empty:

```sh
op item create --category login --title netbird --vault raspi
```

| Item | What you enter | What the deploy generates |
|---|---|---|
| `cloudflare` | API token as `password`, and `zone_id` | |
| `cifs` | `readonly_username`, `readonly_password`, `readwrite_username`, `readwrite_password` | |
| `dockerhub` | Username, and an access token as `password` | |
| `restic` | Repository `password` | |
| `pihole` | Admin `password` | |
| `vaultwarden` | Admin page's `password`, its hash as `admin_token`, `smtp_email`, and a Gmail app password as `smtp_password` | |
| `beszel` | Admin's email as `username`, and `password` | A password for each user in `BESZEL["users"]` |
| `memos` | Admin's username and `password`, for signing in without Kanidm | |
| `syncthing` | Web page's username and `password` | |
| `navidrome` | Admin's username and `password`, used only without oauth2-proxy | |
| `halo` | One field for each value in `HALO["secret_env"]`, such as `tomorrow_io_api_key` | |
| `reserve` | Username, `password` and `api_base_url`, used only with `RESERVE` | |
| `scribe` | `press_token`, which has to match the one on the machine that converts the books | `session_key`, `shim_passphrase`, `shelf_api_key` |
| `asus-router` | An ssh key, for the [router script](remote-access.md#the-router-and-ipv6) | |
| `kanidm` | | `admin_password`, `idm_admin_password`, a `_client_secret` for each service and a `_reset_token` for each person |
| `oauth2-proxy` | | `cookie_secret` |
| `netbird` | `pat`, [once, after the first sign-in](setup.md#6-sign-in-and-finish-netbird) | Everything else |
| `chat` | | `session_key`, `mcp_api_key`, `mcp_server_key` |
| `represent`, `nib` | | `session_key` |

> [!CAUTION]
> Two values can't be replaced if they are lost:
>
> - **`password` on `restic`.** Without it, every backup is unreadable.
> - **`encryption_key` on `netbird`.** Without it, NetBird can't read its data, and every device has to join again.

Each share in `CIFS` uses the `readonly` or the `readwrite` login, chosen by its `creds` setting.

## Use Bitwarden instead

Set these in the terminal you deploy from:

```sh
export BW_SESSION="$(bw unlock --raw)"
bw sync
export SECRET_BACKEND=bw
```

In fish, use `set -x BW_SESSION (bw unlock --raw)` and `set -x SECRET_BACKEND bw`. The items and fields are the same, in a folder called `raspi`.

| Variable | What it sets | Default |
|---|---|---|
| `SECRET_BACKEND` | `op` for 1Password or `bw` for Bitwarden | `op` |
| `OP_VAULT` | The vault's or folder's name | `raspi` |
| `BW_SESSION` | The session of an unlocked Bitwarden vault | |
