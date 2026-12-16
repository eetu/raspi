# Services

Every web service has an address under your domain, over HTTPS. Except for the NetBird server, they answer only to the local network and the NetBird mesh.

| Service | Address | Purpose | Sign-in |
|---|---|---|---|
| [Pi-hole](https://pi-hole.net) | `pihole.` | Ad blocking and DNS for the network | Kanidm, at the proxy |
| [Unbound](https://nlnetlabs.nl/projects/unbound/) | | Recursive DNS resolver behind Pi-hole | |
| [Traefik](https://traefik.io) | | Reverse proxy, with a wildcard certificate | |
| [Kanidm](https://kanidm.com) | `idm.` | Accounts and single sign-on | Kanidm |
| [oauth2-proxy](https://oauth2-proxy.github.io/oauth2-proxy/) | `auth.` | Sign-in for services that have none | Kanidm |
| [NetBird](https://netbird.io) | `netbird.` | Remote access over WireGuard, and its dashboard | Kanidm, in the app |
| [Vaultwarden](https://github.com/dani-garcia/vaultwarden) | `vault.` | Passwords, for Bitwarden apps | App account or Kanidm |
| [Memos](https://www.usememos.com) | `memo.` | Notes | App account or Kanidm |
| [Navidrome](https://www.navidrome.org) | `music.` | Music from the NAS | Kanidm, at the proxy |
| [Yarr](https://github.com/nkanaev/yarr) | `rss.` | RSS reader | Kanidm, at the proxy |
| [Syncthing](https://syncthing.net) | `syncthing.` | File synchronisation | Kanidm, at the proxy |
| [Scribe](https://github.com/eetu/scribe) | `scribe.` | Copies an Audible library to the NAS as M4B files | Kanidm, in the app |
| Scribe shelf | `shelf.` | That library for apps that work with Audiobookshelf | API key |
| [VuIO](https://github.com/vuiodev/vuio) | | DLNA server for films, found by players such as VLC | None |
| [tracker](https://github.com/eetu/scene) | `tracker.` | Module music player | None |
| [party](https://github.com/eetu/scene) | `party.` | Demoscene archive player | None |
| [Halo](https://github.com/eetu/halo) | `halo.` | Home control dashboard | None |
| [Chat](https://github.com/eetu/chat) | `chat.` | Chat for language models that run on another machine | Kanidm, in the app |
| chat-mcp | `mcp-chat.` | Chat's tools for AI assistants, over MCP | API key |
| AI servers | `ai.`, `comfy.`, `stt.`, `tts.` | Ollama, ComfyUI and speech, on another machine | None |
| nib | `nib.` | SVG editor | Kanidm, in the app |
| represent | `represent.` | Presenter for demo scripts | Kanidm, in the app |
| supersaw | `supersaw.` | Synthesiser in the browser | Kanidm, at the proxy |
| dice | `dice.` | Dice for several players | None |
| [zot](https://zotregistry.dev) | `registry.` | Private container registry | None |
| [ocular](https://github.com/eetu/ocular) | `ocular.` | Camera app, on the camera board | Kanidm, at the proxy |
| [ntfy](https://ntfy.sh) | `ntfy.` | Push notifications | None |
| [Gatus](https://github.com/TwiN/gatus) | `gatus.` | Uptime checks and status page | Kanidm, at the proxy |
| [Beszel](https://github.com/henrygd/beszel) | `beszel.` | CPU, memory, disk and container statistics | App account or Kanidm |
| [raspi-dashboard](https://github.com/eetu/raspi-dashboard) | `dashboard.` | Gatus, Beszel and Trivy on one page | Kanidm, at the proxy |
| [Trivy](https://github.com/aquasecurity/trivy) | | Scans containers for vulnerabilities | |
| [restic](https://restic.net) | | Nightly backups | |

Beside Halo, a timer runs [fmi-pv-forecast-runner](https://github.com/eetu/fmi-pv-forecast-runner) every three hours to fetch a solar forecast.

> [!WARNING]
> A service marked "None" is open to everybody on the local network and the mesh. Don't add one to `TRAEFIK["public_hosts"]`, which is the list of names that the whole internet can reach. ntfy in particular lets anyone read and write every topic.

On a new server, the services marked "at the proxy" may be open on the local network until the second deploy, because oauth2-proxy gets its secret from the first one. Pi-hole, Yarr and Syncthing are closed from the start.

## Choose what runs

Comment out a service's block in `group_data/all.py` and deploy. The service is stopped and its address goes away, but its data stays in `/var/lib`. [CLAUDE.md](../CLAUDE.md) explains how to add a new one.

## DNS records

Pi-hole answers for every address on the local network. A service with `public_dns: True` also gets a record on Cloudflare, so that a laptop or phone can look it up with any DNS server. That record holds the Pi's local address, so it doesn't open anything to the internet.

Only `netbird.` points at your public address.

> [!WARNING]
> Every deploy deletes the zone's A records that point at the Pi's local address and don't belong to a service with `public_dns`. If something else keeps records for the same address in that zone, such as keel, a deploy removes those too.

## Get notifications on a phone

1. Install the ntfy app for [iOS](https://apps.apple.com/app/ntfy/id1625396347), or for Android from [Google Play](https://play.google.com/store/apps/details?id=io.heckel.ntfy) or [F-Droid](https://f-droid.org/en/packages/io.heckel.ntfy/).
2. In the app's settings, add `https://ntfy.yourdomain.com` as a server. Leave the username and password empty.
3. Subscribe to `raspi-alerts`, which is where the server sends its alerts. `NTFY["topic"]` changes the name.

Send yourself a test:

```sh
curl -d "Test" https://ntfy.yourdomain.com/raspi-alerts
```

Away from home, the phone gets notifications only while it's connected to the mesh, so leave the NetBird app running.

## Set up Vaultwarden

Vaultwarden works with every Bitwarden app, and an app can be signed in to it and to bitwarden.com at the same time.

Before the first deploy, make a hash of the admin page's password:

```sh
brew install argon2
printf 'your-password' | argon2 "$(openssl rand -base64 24)" -id -t 3 -m 16 -p 4 -l 32 -e
```

Save the output, which starts with `$argon2id$`, in the `admin_token` field of the `vaultwarden` item, and the password itself in its `password` field.

After the deploy, open `https://vault.yourdomain.com` and create your account. In a Bitwarden app, choose **Self-hosted** as the region when you add the account, and enter the same address.

> [!WARNING]
> Registration stays open, so anybody on the local network or the mesh can create an account. Turning it off on the admin page doesn't last, because each deploy deletes the settings saved there. To close it for good, change `SIGNUPS_ALLOWED` to `false` in `tasks/secrets.py` after you have registered, and run `tasks/secrets.py` and `tasks/vaultwarden.py` as described in [Change a secret](operations.md#change-a-secret).
