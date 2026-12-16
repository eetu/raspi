# Deploys and updates

## Deploy a change

```sh
uv run pyinfra inventory.py deploy.py --limit raspi
```

Repeating a deploy is safe, because it changes only what differs. Without `--limit` it covers every board in `inventory.py`. Add `-y` to skip the confirmation.

You can also run single tasks instead of the whole deploy:

```sh
uv run pyinfra inventory.py tasks/gatus.py --limit raspi
```

Always use `--limit` with single tasks. A task that is named this way runs on every board it's given, even one that shouldn't have the service.

## Change a secret

Change the value in the vault. Then write the secrets to the Pi and run the task of the service that uses it, which restarts the service:

```sh
uv run pyinfra inventory.py tasks/secrets.py tasks/halo.py --limit raspi
```

Use `tasks/traefik.py` for the Cloudflare token and `tasks/cifs.py` for the NAS logins.

## Updates

| What | How it updates |
|---|---|
| System packages | Security patches every day, and everything else during a deploy, at most once in 24 hours |
| Most containers | On their own, when a newer image is published under the same tag |
| Vaultwarden and Gatus | During a deploy, to the newest release with the same major version |
| Kanidm, NetBird and the programs that aren't containers | When you change `version` or the image's tag in `group_data/all.py`, and deploy |

A security patch that needs a restart restarts the Pi at 04:00.

Once a day, a check compares Traefik and NetBird with their newest releases and sends a notification if either is behind.

> [!CAUTION]
> Be careful with Kanidm's version. 1.10.3 crashes on a Pi 4, which is why the version is fixed.

The Docker Hub login in the vault raises the limit on how many images the Pi may download.

## Read the logs

Every service is a systemd unit, so `journalctl -u <service>` on the Pi shows its log. Logs are kept in memory, up to 64 MB, to spare the card. A restart therefore clears them.
