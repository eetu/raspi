# Raspi IaC

Agentless infrastructure-as-code for a fleet of Raspberry Pis, using **pyinfra**
(Python, SSH-only, no agents). Two hosts today:

- **raspi** — Pi 4 (1 GB), the full home server (every feature).
- **raspo** — Pi 3 B+, a small **camera node** (base hardening + the `camera`
  vision app + a beszel telemetry agent; no DNS/proxy/apps).

Which tasks run on which host is driven by a **feature map** — see *Hosts &
features* below.

## Deploy

```fish
# Secrets come from 1Password via the desktop-app CLI integration — the first
# `op` call in a deploy triggers Touch ID, cached for the rest. No env var.
uv run pyinfra inventory.py deploy.py --limit raspi   # the full server
uv run pyinfra inventory.py deploy.py --limit raspo   # the camera node
```

`--limit <group>` targets one host; omit it to deploy both. `-y` skips the
interactive confirmation (needed for non-interactive runs). A camera-node deploy
touches no secrets at all. Idempotent — safe to re-run.

Secrets backend is pluggable via `vault.py` (env `SECRET_BACKEND=op|bw`, default
`op`; `OP_VAULT` names the vault, default `raspi`). The legacy Bitwarden backend
still works — `set -x BW_SESSION (bw unlock --raw)` then `SECRET_BACKEND=bw …`.

## Validate before commit

```fish
uv run ruff check .      # lint
uv run ruff format .     # format
```

No dry-run mode in pyinfra — linting + a careful read is the pre-commit check.

A save hook runs `ruff format` automatically, which removes unused imports. When adding a new import, always include the code that uses it in the same edit — never add an import alone in one step and the usage in a separate step.

## Key files

| File | Purpose |
|---|---|
| `deploy.py` | Entry point — includes each task in `DEPLOY` whose feature is in the host's `FEATURES` |
| `group_data/features.py` | Ordered `DEPLOY` manifest (task → feature) + `validate()` for feature sets |
| `inventory.py` | SSH targets, grouped per host (`raspi`, `raspo`) — gitignored |
| `group_data/<host>.py` | Per-host `FEATURES` set (`raspi.py`, `raspo.py`) |
| `group_data/all.py` | All service config (ports, versions, images) — gitignored, shared by all hosts |
| `group_data/all.example.py` | Template for `all.py` — keep in sync when adding services |
| `vault.py` | Secret helpers — pluggable backend (1Password / Bitwarden), fetched at deploy time |
| `tasks/` | One file per service |

## Hosts & features

Multi-host selection is **coarse**: each host picks a set of **features** (task
bundles), not individual services. This avoids making all ~40 tasks individually
host-aware.

- `inventory.py` defines pyinfra **groups** — the variable name *is* the group
  name (`raspi = [...]`, `raspo = [...]`). pyinfra loads `group_data/<group>.py`
  for each, plus `group_data/all.py` for all hosts.
- `group_data/<host>.py` declares `FEATURES` (a set) → `host.data.FEATURES`.
  raspi lists every feature (deploy identical to pre-multi-host); raspo lists
  `{base, camera, telemetry}`.
- `group_data/features.py` holds the ordered `DEPLOY` manifest — `(task_module,
  feature)` tuples preserving execution order (incl. the kanidm OIDC bootstrap
  chain) — plus `FEATURE_DEPS` (hard deps, e.g. `apps`→`containers`) and
  `validate()`. `deploy.py` includes a task only when its feature is in the
  host's `FEATURES`, and **warn-skips** a task whose file doesn't exist yet (so a
  declared-but-unbuilt feature is non-blocking).
- Features: `base` (bootstrap, shell, hardening, network_restrict,
  network_monitor, secrets, host_discover), `dns`, `vpn` (the NetBird coordinator +
  this host's routing peer — see *NetBird* below; depends on `containers`, `proxy`
  and `sso`), `proxy`, `containers` (podman), `storage`,
  `backup`, `ddns`, `sso`, `monitoring`, `apps`, `chat`, `scribe`, `camera`
  (Pi-camera enable + the `ocular` app), `telemetry` (off-hub beszel-agent).
- `tasks/util.py` `feature(name)` lets a shared `base` task (e.g.
  `tasks/secrets.py`) skip wiring tied to a feature this host lacks. Cross-cutting
  base tasks gate their per-feature blocks with it — so a camera node writes no
  app secrets, opens no app ports, etc.

**Add a feature / host:** add the task(s) to `DEPLOY` with a feature tag (+ a
`FEATURE_DEPS` entry if it has hard deps); add `FEATURES` to the host's
`group_data/<host>.py`; gate any shared base-task blocks with `feature()`.

### The camera node (raspo)

A Pi 3 B+ with the official camera module. Runs `base` + `camera` + `telemetry`:
- `tasks/camera.py` — apt `python3-picamera2` + Pillow + numpy + venv; enables
  `camera_auto_detect`.
- `tasks/ocular.py` — **native deploy** (not a container) of the `ocular`
  camera-vision app. Pulls the self-contained release tarball (backend src +
  built SPA + VERSION) published by ocular's Release workflow —
  `OCULAR["version"]` (`"main"` rolling, default, or a pinned `vX.Y.Z`) — so the
  deploy never ships a stale local `dist`; the Pi curls it from github.com
  (per-service cgroup egress restriction doesn't apply to the root deploy), the
  published `.sha256` gating re-download + restart. Extracts to `/opt/ocular`,
  makes a `--system-site-packages` venv (picamera2 from
  apt, fastapi/uvicorn from pip), renders `/etc/ocular/config.json` from the
  `OCULAR` dict, and runs a sandboxed systemd unit with camera `DeviceAllow` +
  `video` group. raspi's Traefik proxies `ocular.{domain}` to raspo's LAN IP (the
  off-host AI/COMFY pattern), SSO-gated, with a `/status` monitor router.
- `tasks/beszel_agent.py` — native beszel-agent reporting to raspi's hub.

Notes: a fresh camera-node bring-up needs passwordless sudo for the deploy user
(as on raspi). The Pi 3 B+ thrashes on heavy apt installs (the libcamera pull can
hang it — power-cycle + re-run is safe, deploys are idempotent).

## Service patterns

### Native binary (Traefik, Yarr, VuIO, Syncthing, netbird agent)
Use when: single static binary, no container needed.

1. Download binary from GitHub releases, version-stamped to `/usr/local/bin/.{service}-version`
2. Create data dir under `/var/lib/{service}/`
3. Write secrets to `/etc/secrets/{service}.env` (mode 600)
4. Write systemd unit to `/etc/systemd/system/{service}.service` with sandboxing (see below)
5. `systemd.service(running=True, enabled=True, daemon_reload=True)`
6. Hash-based restart detection (stamp file under `/etc/systemd/system/`)

### Podman Quadlet (Vaultwarden, Gatus, ntfy, Halo, Navidrome, Memos, Kanidm)
Use when: upstream provides a container image.

1. Resolve image tag via `tasks/util.resolve_latest()` if `resolve_latest=True`
2. Create data dir under `/var/lib/{service}/`
3. Write secrets to `/etc/secrets/{service}.env` (mode 600)
4. Write quadlet to `/etc/containers/systemd/{service}.container`
5. Run `/usr/lib/systemd/system-generators/podman-system-generator` to regenerate units
6. `systemd.service(running=True, daemon_reload=True)`
7. Hash-based restart: separate stamps for quadlet hash and env file hash

## Required vs optional services

The deploy is opinionated about which services are core and which are à la carte. Tier matters for *how* a service is wired:

- **Required** — strict `from group_data.all import X`. If someone comments the block out by mistake the deploy fails loud at plan time instead of silently shipping a Pi with no reverse proxy / DNS / SSO / auth gateway. Members: `NETWORK`, `TRAEFIK`, `KANIDM`, `KANIDM_OIDC_CLIENTS`, `KANIDM_PERSONS`, `UNBOUND`, `PIHOLE`, `NETBIRD`, `OAUTH2_PROXY`, `CIFS`, `HOSTS`, `SHELL`. This is the baseline a fork can ship as-is: networking + DNS + reverse proxy + SSO + hardening, no application services. (Note: "required" means the *dict* is always present in the shared `all.py` so hard imports resolve on every host — it does **not** mean the service's task runs everywhere. Which tasks run is feature-gated per host: the raspo camera node runs none of DNS/proxy/SSO, only `base` + `camera` + `telemetry`.)
- **Optional** — `X = optional("X")` from `tasks.util` plus `if X:` guards. Comment the dict in `group_data/all.py` to retire the service without breaking the deploy. Everything that isn't required is optional: `RESTIC`, `EMAIL`, `HALO` (+ `FMI_PV_FORECAST`), `NAVIDROME`, `VAULTWARDEN`, `MEMOS`, `REPRESENT`, `YARR`, `SYNCTHING`, `VUIO`, `BESZEL`, `CHAT` (+ off-Pi `AI`/`COMFY`/`STT`/`TTS`), `MCP_CHAT`, `TRIVY`, `GATUS`, `NTFY`, and the self-hosted-audiobook stack `SCRIBE` + `SHIM` + `SHELF`.
- **Bundles & ripples** — a few optional dicts carry dependencies:
  - **Scribe stack** is all-or-none: comment `SCRIBE`, `SHIM`, `SHELF` together to retire the audiobook app. `SCRIBE` gates `tasks/scribe.py`; the ffmpeg "press" worker is off-Pi (Mac mini) so retiring it is just dropping the press URL.
  - **NTFY is the alert sink.** It degrades gracefully: `tasks/gatus.py` drops its alerting block + per-endpoint alert refs (stays a passive status page), `tasks/restic.py` skips the prune-failure alert, `tasks/trivy.py` keeps scanning but its ntfy pushes no-op, and `tasks/network_monitor.py` (alert-only) stops + disables its timer entirely.
  - **HALO/FMI_PV_FORECAST** — `FMI_PV_FORECAST` is independently optional inside `tasks/halo.py`; retiring `HALO` disables both the dashboard and the PV timer.

### Retiring an optional service

1. Comment the service's dict in `group_data/all.py`.
2. Run the deploy. The task drops into its cleanup branch (stops + disables the systemd unit) and dependent tasks (`tasks/traefik.py`, `tasks/secrets.py`, `tasks/gatus.py`, …) drop the wiring tied to that dict.
3. State on disk (`/var/lib/{service}`, vault item, Kanidm OIDC client, `/etc/secrets/{service}.env`) stays untouched so re-adding the block + redeploying is a clean rollback.

### Making a service retirement-safe

1. **Consumers** — replace every `from group_data.all import X` with `X = optional("X")` and guard module-level uses with `if X:`.
2. **Subdomain registry** — `_SUBDOMAIN_SOURCES` in `group_data/all.py` is built from `_SUBDOMAIN_NAMES` via `globals().get(name)`, so a commented-out dict just drops out; no change needed.
3. **Traefik** — `tasks/traefik.py` is registry-driven: add a `(name, DICT, default_prefix)` tuple to `ROUTES` (the dict is an `optional()` lookup). A route whose dict is `None` is skipped automatically — routers + services for required hosts (pihole, idm, auth) plus the wildcard-cert declaration on the idm router stay put. Only special host shapes (extra monitor routers, oauth2 chains, non-default upstream scheme) need bespoke handling.
4. **Secrets** — gate the service's `/etc/secrets/{service}.env` write in `tasks/secrets.py` behind `if X:` so a retired service stops getting a secret file.
5. **Gatus** — gate the matching endpoint snippet on the dict's presence (see `_halo_endpoint` / `_shelf_endpoint` in `tasks/gatus.py`). Skipping this means gatus alerts on a 404 it caused itself.
6. **The service's own task** — top-level branch on the dict; cleanup branch stops + disables the unit(s), full deploy branch does the usual work. See `tasks/navidrome.py` for the canonical shape.

## Refactoring while adding services

When planning a new service, look for opportunities to clean up existing code that the new service makes awkward — duplicated config keys, repeated patterns that can be looped, hardcoded values that should come from `all.py`. Propose these refactors as part of the plan, not as separate follow-up work.

## Adding a new service — checklist

- [ ] `group_data/all.example.py` — add config dict (host, port, version/image)
- [ ] `group_data/all.py` — mirror the same change verbatim (the file holds no secret values; AI assistants may edit it directly)
- [ ] `vault.py` — add helper function + docstring entry if secrets needed
- [ ] `tasks/{service}.py` — new task file following the pattern above
- [ ] `tasks/traefik.py` — add a `(name, DICT, default_prefix)` tuple to the `ROUTES` registry (DICT resolved via `optional()`); import the dict (if web-accessible). Only special host shapes (extra monitor routers, oauth2 chains, non-http upstream) need bespoke handling beyond the tuple. The `internal-only` allowlist is applied for you — a new route is LAN/mesh-only unless you add its subdomain to `TRAEFIK["public_hosts"]`, which you almost certainly should not. Hand-written router blocks must call `_mw_yaml(host_prefix)` themselves.
- [ ] `group_data/all.py` — append the service's name to `_SUBDOMAIN_NAMES` (if web-accessible). DNS wiring is derived from each dict's optional `"public_dns": True` flag: opt-in lands in `PUBLIC_SUBDOMAINS` (Cloudflare A record pointing at the **LAN IP** + Pi-hole split-DNS), default lands in `INTERNAL_SUBDOMAINS` (Pi-hole only, LAN/mesh clients). Wildcard TLS cert covers both. `public_dns` only controls whether the name is resolvable in *public DNS* — it does **not** expose the service to the internet: the record points at a private LAN IP, and reachability is decided separately by Traefik's `public_hosts` allowlist. Only `netbird` is genuinely internet-facing, and its records are WAN-pointing and owned by `tasks/ddns.py` (so it is deliberately absent from `_SUBDOMAIN_NAMES`).
- [ ] `tasks/network_restrict.py` — add to `RESTRICTED` list if the service is LAN-only
- [ ] `group_data/all.py` — append `/var/lib/{service}` to `RESTIC["paths"]` if the service has persistent state worth restoring on a blank Pi
- [ ] `group_data/features.py` — add `("{service}", "{feature}")` to `DEPLOY` (this replaces the old `deploy.py` `local.include` line; deploy.py includes by feature). Tag it `apps` for a standard Pi-4 web service, or a new feature if it's a distinct role.
- [ ] Secret store — create the item in the `raspi` 1Password vault before deploying

## Secrets handling — AI assistants read this

**Do NOT read secret values into your context.** All live credentials are in
`/etc/secrets/*` on the Pi (env files written by `tasks/secrets.py`) and in
the `raspi` 1Password vault. `group_data/all.py` itself contains only
non-secret config plus references to vault field names (e.g. the `secret_env`
dict in `HALO` maps env var → field name) — it is safe to read and to edit
when mirroring additions made to `group_data/all.example.py`.

**Banned operations** (these dump plaintext into the conversation transcript):
- `ssh raspi sudo cat /etc/secrets/...`
- `ssh raspi sudo grep ... /etc/secrets/...`
- `ssh raspi -- env` after sourcing a secret file
- Any `echo $SECRET_VAR`, `printenv FOO`, `set | grep ...` that surfaces a value
- Reading raw values via `op read op://...`, `op item get <item>` (full JSON
  includes values), or `bw get item ...`. Structure probes that strip values are
  fine — item titles, field *labels*/types (`op item get X --format json | jq '[.fields[]|{label,type}]'`),
  `op item list`, `op vault list` — values are not.

**Allowed operations** (secret stays inside the shell, never echoed):
- `ssh raspi sudo systemctl restart <svc>` / `status` / `journalctl -u <svc>` (provided the service doesn't log its own secrets)
- `ssh raspi sudo systemd-run --pipe --quiet --property=EnvironmentFile=/etc/secrets/foo.env -- curl -fsS -H "Authorization: Bearer $TOKEN" https://...`
- `ssh raspi 'sudo bash -c ". /etc/secrets/foo.env && curl ... > /tmp/out"'` then read `/tmp/out` (only if output is not the secret itself)
- `ssh raspi sudo ls -la /etc/secrets/` (filenames only, no contents)
- `ssh raspi sudo stat /etc/secrets/foo.env` (size/mode/mtime, no contents)
- `ssh raspi sudo sha256sum /etc/secrets/foo.env` (hash for change detection)

Rule of thumb: it's fine to *use* a secret in a remote command, never to *transport* it into the assistant's context.

## Secrets (1Password, pluggable)

`vault.py` is the single secret-access layer. A thin `Backend` (5 primitives:
`read_login` / `read_field` / `read_ssh_key` / `write_field` / `item_exists`)
sits under stable, vendor-neutral public helpers the task files call — so the
store is never hardwired into tasks. Two backends ship:

- **`op` (default)** — 1Password CLI via the desktop-app integration. No session
  env var; the first call prompts Touch ID (cached ~10 min). Enable in 1Password
  → Settings → Developer → "Integrate with 1Password CLI".
- **`bw` (legacy)** — Bitwarden CLI, needs `BW_SESSION`. Kept as a working
  fallback; revisit if it drifts from the op backend.

Select with `SECRET_BACKEND=op|bw` (default `op`) and `OP_VAULT=<name>` (default
`raspi`). Items live in one vault/folder named `raspi`. See the `vault.py`
docstring for the full item/field map. pyinfra fetches secrets locally at deploy
time and writes them to `/etc/secrets/` on the Pi (never committed to git).

Two 1Password migration quirks baked into the op backend: (1) an item's SSH key
private half is read via `op read "op://<vault>/<item>/private key?ssh-format=openssh"`
(the JSON value is empty for SSHKEY fields); (2) a field name containing a dot
(e.g. beszel's `user_pw_<email>`) is stored by 1Password as a *section*
`user_pw_<local@host>` + field `com`, so `read_field` also matches the
reconstructed `section.label` form.

CIFS (NAS) credentials live in a single `cifs` item holding two shared logins
(`readonly_username`/`readonly_password`, `readwrite_username`/`readwrite_password`
— the BT8 NAS caps accounts at 5, so shares split across these two). Each CIFS
dict entry in `all.py` picks one via its `creds` key; a new mount just picks a
login, no new vault fields.

### Rotating a secret

`tasks/secrets.py` is the sole owner of writing all `/etc/secrets/*` files. Service tasks detect secret changes by hashing the on-disk file after it has been written — they never read from the secret store directly. To rotate a secret and restart the affected service in one shot:

```fish
uv run pyinfra inventory.py tasks/secrets.py tasks/<service>.py
```

Examples:
- `tasks/secrets.py tasks/halo.py` — rotate Halo credentials
- `tasks/secrets.py tasks/traefik.py` — rotate Cloudflare API token
- `tasks/secrets.py tasks/cifs.py` — rotate NAS credentials (remounts shares)

## Security hardening

### Filesystem sandboxing (native binaries)
All native binary services use systemd sandboxing: `ProtectSystem=strict` (read-only root filesystem with explicit `ReadWritePaths`), `ProtectHome=yes`, `PrivateTmp=yes`, `ProtectKernelTunables/Modules/ControlGroups`, `RestrictNamespaces`, `LockPersonality`, and `CapabilityBoundingSet` limited to only what the service needs. A compromised binary can only write to its own data directory.

### Network egress restrictions
LAN-only services (beszel-hub, beszel-agent, chat, dice, mcp-chat, navidrome, nib, ntfy, oauth2-proxy, ocular, party, raspi-dashboard, represent, scribe, supersaw, syncthing, tracker, transcoder, vuio, zot) are blocked from reaching the internet via nftables rules with cgroup-based matching (`tasks/network_restrict.py`). Allowed destinations: localhost, LAN CIDR, both NetBird mesh ranges (v4 + v6), SSDP multicast, plus link-local broadcast + `ff12::8384` for Syncthing local discovery. Blocked attempts are logged with `BREACH:<service>:` prefix in the kernel journal, including destination IP. The authoritative list is `RESTRICTED` in `tasks/network_restrict.py` — keep this paragraph in sync when entries change.

### Network breach monitoring
A systemd timer (`tasks/network_monitor.py`) runs every 15 minutes, checks the journal for `BREACH:` entries, and sends an urgent ntfy alert with the service name, blocked packet count, and destination IP.

### Adding network restrictions to a new service
1. Add the service name to the `RESTRICTED` list in `tasks/network_restrict.py`
2. If the service needs specific non-LAN destinations (e.g., SSDP multicast), add an accept rule before the drop rules

## SSO/OIDC (Kanidm)

`tasks/kanidm.py` runs the server. `tasks/kanidm_oidc.py` is the integration step — creates persons and OAuth2 clients via the Kanidm REST API after the server is healthy. **Two-deploy bootstrap is the canonical flow** for any new service that needs the Kanidm client secret: deploy 1 registers the client in Kanidm and writes the generated secret to the vault; deploy 2 reads the secret back out and wires it into the service. Both deploys are otherwise idempotent.

To wire a new service into SSO:

1. Add an entry to `KANIDM_OIDC_CLIENTS` in `group_data/all.py` (set `disable_pkce=True` if the client doesn't support it). Mirror the change to `group_data/all.example.py`.
2. In the service task, look up the entry with `KANIDM_OIDC_CLIENTS.get(name)` and only configure SSO when both the entry exists *and* `vault.kanidm_oidc_secret(...)` returns non-empty. This keeps OIDC truly optional — removing the entry (or starting with an empty dict) deploys the service without SSO; the empty-secret guard also handles the first deploy where the secret hasn't been generated yet.
3. Place the `local.include("tasks/{service}.py")` line *after* `tasks/kanidm_oidc.py` in `deploy.py` so the secret exists by the time the service task runs on deploy 2.

### Two integration variants

Pick whichever the service supports — the gating logic is the same in both:

**Env-based** (Vaultwarden, Beszel, Gatus): the service reads OIDC config from environment variables. `tasks/secrets.py` writes them to `/etc/secrets/{service}.env` only when `vault.kanidm_oidc_secret(...)` returns non-empty, and the service task includes the env file via `EnvironmentFile=` in its unit/quadlet. No post-deploy API call needed.

**REST-based** (Memos): the service has no OIDC env vars and exposes a REST API to register identity providers post-startup. `tasks/secrets.py` writes the client secret into `/etc/secrets/{service}.env` (along with bootstrap admin credentials), then the service task adds a `server.shell` step that, in order:

1. Sources `/etc/secrets/{service}.env`
2. Polls a readiness probe (`/healthz` or equivalent)
3. POSTs to the user-creation endpoint to bootstrap an admin from the vault (`|| true` — repeat calls 4xx once the user exists, that's fine)
4. POSTs to the auth endpoint to obtain a session/token
5. GETs the IdP list and skips if the entry is already present (`grep -qx 'Kanidm'`)
6. POSTs the IdP body with the bearer/cookie obtained in step 4

`tasks/memos.py` is the reference implementation — copy the shell layout when adding a new REST-bootstrapped service.

### When the API contract differs from the docs

When implementing a REST-based variant, **verify the actual API on the running container before trusting upstream docs**. Probing tactics that have proven necessary:

- `curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:{port}/<endpoint>` to find which paths exist (404 vs 401 vs 501 distinguishes "not implemented" from "needs auth" from "wrong path")
- `curl -sS -i ...` to inspect headers — some services use non-standard cookie headers (`Grpc-Metadata-Set-Cookie`) that curl's `-c` jar drops; in those cases parse the access token out of the JSON body and use `Authorization: Bearer ...` instead
- Try both flat `{username, password}` and wrapped `{user: {...}}` body shapes when a 400 says "invalid {field}: " — wrapper conventions vary
- The same applies to enum values (`type: "OAUTH2"` vs integer enum) and field-name casing

Note any version-specific quirks in code comments so the next person reading the task doesn't repeat the discovery work.

## Traefik

- TLS via Cloudflare DNS challenge (wildcard cert for `*.{domain}`)
- Static config: `/etc/traefik/static.yaml`
- Dynamic config: `/etc/traefik/dynamic/services.yaml` (file provider, hot-reload)
- All services bind to `127.0.0.1:{port}` — Traefik is the only public listener
- Adding a service: add a `(name, DICT, default_prefix)` tuple to the `ROUTES` registry in `tasks/traefik.py` (absent/commented dict → route auto-skipped)

### The internal-only allowlist — read before adding a route

Public TCP 443 is forwarded to Traefik so the NetBird coordinator is reachable from
the internet. Traefik matches on **Host header, not source IP**, so without a filter
every vhost on the box would answer anyone who sets the header. An `internal-only`
`ipAllowList` middleware (LAN CIDR + both NetBird mesh ranges + loopback) is therefore
attached to **every** router by default; only the subdomains named in
`TRAEFIK["public_hosts"]` opt out.

This is deny-by-default on purpose: a route added without thinking about exposure ends
up LAN-only rather than silently internet-facing. Two consequences worth knowing:

- Routers generated *outside* the `ROUTES` loop (the required `pihole*`/`idm`/`auth`
  blocks and the `*-monitor` bypass routers) don't inherit it automatically — they call
  `_mw_yaml(host_prefix)` explicitly. Anything hand-written must too.
- `idm` is allowlisted, so a browser that is neither on the LAN nor on the mesh cannot
  reach the Kanidm login page. Off-LAN peers enrol with a setup key instead, which needs
  no browser. Add `"idm"` to `public_hosts` to trade that for remote SSO login.

## NetBird (replaces WireGuard)

`tasks/netbird.py` runs the coordinator as two quadlets — `netbird-server`
(`netbirdio/netbird-server`: management + signal + relay + STUN + an embedded Dex IdP,
SQLite store) and `netbird-dashboard`. `tasks/netbird_agent.py` enrols *this* host as
the routing peer that carries LAN traffic; without it there is a control plane and no
path in. Reachable at `netbird.{domain}`, which is the only name in the zone pointing at
the **WAN** (A + AAAA maintained by `tasks/ddns.py`) rather than the LAN IP — which is
why it must stay out of `_SUBDOMAIN_NAMES`.

**Almost everything is automated; exactly one step is not.** `NB_SETUP_PAT_ENABLED=true`
lets the unauthenticated `POST /api/setup` return a plaintext API token, which
`tasks/netbird_bootstrap.py` captures into the vault. `tasks/netbird_reconcile.py` then
drives every piece of account state over the API — settings, groups, setup keys, routes,
nameserver groups, the Kanidm connector, admin roles — and rotates its own token before
NetBird's 365-day cap. Every NetBird secret is machine-generated via
`vault._get_or_create`, so no 1Password *field* is hand-created; only the empty `netbird`
item, as for any other service.

### The one manual step, and why it cannot be removed

**NetBird binds an identity to an account by its Dex `sub`, with no email fallback.**
`getAccountIDWithAuthorizationClaims` joins an existing account only when the JWT carries
the `wt_account_domain` + `wt_account_domain_category` claims (Auth0/Zitadel-style, which
Kanidm cannot emit and Dex does not synthesise); otherwise `GetAccountIDByUserID` looks up
strictly by `sub` and, on a miss, *creates a new account*. So the account `/api/setup`
creates — owned by a local-connector user — can never be logged into via Kanidm. Neither a
same-domain owner email nor a `POST /users` invite changes this: an invite creates a *local*
Dex user, whose `sub` still differs from the Kanidm one.

The consequence is a deliberate division of labour:

- `/api/setup` bootstraps the **server** (and the Kanidm connector, which is global — it
  lives in `idp.db`, not in any account). Its account is otherwise vestigial.
- The **human's Kanidm login creates the account that matters**, owned by them.
- They mint one API token in the dashboard (User → Access Tokens) and paste it into the
  `netbird` vault item's `pat` field. That is the only manual step.
- From then on `netbird_reconcile.py` uses it, immediately mints its own
  `pyinfra-reconcile` token on that owner and stores that instead — so the pasted token is
  used exactly once and self-rotates thereafter.

Repeat that one step only on a rebuild that loses the store. Do not "fix" this by
re-bootstrapping: the split-account symptom (coordinator peers in one account, your peers
in another) is this mechanism, not a misconfiguration.

**Never delete or recreate the Kanidm connector.** A Dex `sub` is a protobuf of
`{user-uuid} + {connector-id}` — decode one to see it:

```
eetu      -> '\n$f9d272e6-…-7871aa6db65c\x12\x14d9qeu2b9du1c73a90t40'   # connector id
bootstrap -> '\n$3cc18ca5-…-205b0835be11\x12\x05local'                  # local connector
```

A new connector gets a new id, which changes every federated user's `sub`, which by the
rule above hands each of them a brand-new empty account. The connector is global (in
`idp.db`, visible to any account's token), so `tasks/netbird_reconcile.py` matches it by
name and only ever POSTs when absent — leave it that way. The same reasoning is why the
vestigial `/api/setup` account is left in place rather than deleted: removing it needs a
login as the local bootstrap owner, and risks cascading into the connector it registered.
It holds one unused local user and one stale peer record, and costs a few KB.

**Two-deploy bring-up** (the same shape as the Kanidm OIDC chain):

1. Coordinator starts, `/api/setup` mints the API token, reconcile creates the groups,
   the setup key and the Kanidm OIDC connector, and the setup key lands in the vault.
   The agent cannot enrol yet — `secrets.py` ran before the key existed.
2. `secrets.py` writes `/etc/secrets/netbird-setup-key`, the agent enrols, and reconcile
   (which runs *after* the agent, deliberately) resolves the new peer to create the
   routes and the nameserver group.

The Kanidm redirect URI needs no round-trip: Dex authorizes with the bare
`/oauth2/callback`, not the `/oauth2/callback/<connector-id>` form the NetBird docs
describe, so it is registered statically from
`KANIDM_OIDC_CLIENTS["netbird"]["redirect_path"]`. Verified by reading `redirect_uri`
off a live authorize request.

### Enrolling peers, and why `idm` stays internal

Two ways in, and the choice matters because `idm.{domain}` is behind the allowlist:

- **Setup key** — works from anywhere, no IdP involved. The key is in the vault as
  `setup_key_<name>`. Enrols anonymously: the peer gets `user_id: ""`.
- **SSO (`netbird up` with no key)** — opens a browser to Kanidm, so it only works from
  the LAN or from an existing mesh peer. Attaches your real identity to the peer.

SSO enrolment from the LAN is the recommended path, and it keeps working off-LAN
afterwards because **the IdP is involved exactly once, at enrolment**. From then on the
peer authenticates with its own peer credentials, not your identity.

**The trap: `peer_login_expiration_enabled`.** It is `False` in
`NETBIRD["account_settings"]` and must stay that way unless `idm` is made public.
Turning it on makes every SSO-enrolled peer periodically re-authenticate interactively
against Kanidm — and a peer that is off-LAN when its window lapses is stranded, because
it cannot reach `idm` to do so. Setup-key peers are immune (no user identity to expire).
The neighbouring `peer_login_expiration: 86400` is inert while the flag is off.

This is why `idm` is *not* in `TRAEFIK["public_hosts"]`: with LAN-side SSO enrolment plus
setup keys for the first device, exposing the IdP's login page to the internet buys only
remote *dashboard* login — and once any one peer is on the mesh, `idm` is reachable
through it anyway.

**Running these tasks by hand:** `secrets.py` must come *before* `netbird_bootstrap.py`,
because it writes the `netbird.env` the bootstrap sources. A full `deploy.py` run gets
this right (`secrets` is a `base` task); a hand-picked task list easily does not, and the
symptom is an account bootstrapped with stale values.

Credentials self-renew: NetBird caps both API tokens and setup keys at 365 days, so
reconcile mints replacements once they are inside `NETBIRD["renew_within_days"]`. Deploy
at least that often and nothing lapses.

Notes:
- The agent runs with `--disable-dns`. This host *is* the resolver (Pi-hole on :53,
  Unbound on :5335) and the netbird client would otherwise take over `resolv.conf`.
- The server uses `Network=host` because its embedded IdP has to resolve and reach
  `idm.{domain}` to federate Kanidm. It cannot be bound to loopback — the combined
  server takes only the *port* from `listenAddress` — so ufw's default-deny is what
  keeps 8081/9091/9092 off the LAN.
- Mesh DNS: the `home-dns` nameserver group points connected peers at Pi-hole on the
  Pi's *mesh* IP, so `memo.{domain}` resolves to a LAN IP and routes over `home-lan`.
- Router-side setup is manual and not deployable from here: forward public TCP 443,
  UDP 3478 and UDP 51820 to the Pi, and install
  `files/router-update-netbird-firewall.sh` (the Pi's DDNS script invokes it over SSH
  to track the Pi's rotating IPv6 address). The `firewall-start` hook is confirmed
  *not* to fire on stock Asuswrt (verified 2026-08: a firewall rebuild flushed WGSF
  and only the DDNS timer restored it) — it does not need to, because the 5-minute
  DDNS call re-asserts the rules regardless, so a reboot costs minutes of closed
  inbound IPv6 at worst.
- **The router's IPv6 mode must be Native (DHCPv6-PD), not Passthrough.** Asus's setup
  table recommends Passthrough when IPv4 is "Automatic IP", but that assumes the ISP
  SLAACs the WAN segment. On Elisa fibre it does not: DHCPv6 is what is on offer, and
  Native makes the router request the delegation (a **/56** here). Symptom of getting
  this wrong: LAN clients keep an old prefix marked `deprecated` with nothing replacing
  it, the router's own WAN address sits in a *different* prefix, and no AAAA is ever
  published — `tasks/ddns.py`'s `!/deprecated/` filter correctly refuses to advertise a
  dying address. Diagnosed after a 5G→fibre migration left the LAN holding the old 5G
  prefix; a router reboot does not clear it, only switching modes does.
- **udp/51820 is what buys direct peer-to-peer.** NetBird needs no inbound port — peers
  just fall back to the relay — but the relay runs on this same Pi, so relayed traffic
  is a userspace WSS hop on the busiest path. Opening the agent's WireGuard port
  (`NETBIRD["agent_wireguard_port"]`, allowed in `tasks/hardening.py`, forwarded on the
  router) flips `netbird status -d` from `Connection type: Relayed` to `P2P` and puts
  the data path back in kernel WireGuard. All three — client flag, ufw rule, router
  forward — must agree; set the config key to `None` to close it and stay relay-only.

## Backups (restic)

`tasks/restic.py` snapshots service state from `RESTIC["paths"]` to an encrypted repository on the `backups` CIFS share. Daily timer at 03:30 (`raspi-backup.timer`); weekly prune at Sun 04:30 (`raspi-prune.timer`, ntfy alert on failure — the daily backup has no such alert). Prune declares `Conflicts=raspi-backup.service`, which makes systemd **stop** a backup that is still running when prune starts, not wait for it. Repo password lives in the `restic` vault item.

When adding a service with persistent state, append `/var/lib/{service}` to `RESTIC["paths"]` so future blank-slate restores cover it. Add regenerable subdirectories (caches, derived artwork, search indexes) to `RESTIC["excludes"]` to keep snapshots small and avoid overflowing tmpfs `/tmp` during packing.

**Restore-on-blank** runs at deploy time before the app tasks, but after `unbound`, `pihole` and `traefik`, which need a restart to pick up restored state. Triggered either interactively (blank Pi + repo present + TTY) or via `RESTORE=true` env var (cold-start case where the NAS share isn't mounted at plan time yet). Idempotent — `/var/lib/.restic-restored` stamp file blocks subsequent restores until removed.

## Ports in use

| Port | Service |
|---|---|
| 80 / 443 | Traefik |
| 3000 | Halo |
| 3001 | Gatus |
| 3002 | Chat |
| 3003 | Scribe |
| 3004 | Scribe shim (loopback) |
| 3006 | Scribe shelf |
| 3008 | Represent |
| 3009 | Nib (editor + `/mcp`) |
| 3010 | Tracker |
| 3013 | Supersaw |
| 3020 | Party |
| 3021 | Party transcoder (loopback) |
| 3040 | dice |
| 3478 | NetBird STUN (UDP, **internet-facing**) |
| 4533 | Navidrome |
| 5230 | Memos |
| 5335 | Unbound (DNS) |
| 7070 | Yarr |
| 8384 | Syncthing web UI |
| 8080 | Pi-hole web UI |
| 8085 | Vaultwarden |
| 8081 | netbird-server (API + gRPC + relay + embedded IdP) |
| 8082 | netbird dashboard |
| 8088 | Pi-hole DNS |
| 8090 | ntfy |
| 8091 | Beszel hub |
| 8092 | chat-mcp |
| 8443 | Kanidm (HTTPS) |
| 8096 | VuIO (DLNA) |
| 8099 | ocular (camera node, raspo) |
| 9090 | oauth2-proxy |
| 9091 | netbird-server metrics |
| 9092 | netbird-server healthcheck |
| 45876 | beszel-agent (off-hub, e.g. raspo) |

## Memory budget (Pi 4, 1 GB)

Services are capped via `MemoryMax` in systemd units. Avoid adding Postgres or other heavyweight databases — prefer SQLite or embedded storage.
