# raspi

raspi sets up a home server on a Raspberry Pi with [pyinfra](https://pyinfra.com). You flash a fresh Raspberry Pi OS card and fill in a configuration file, and the deploy installs and configures everything else. Run it again to apply a change, or to rebuild the server on a new card from its last backup.

One repository can manage several boards. Here a Pi 4 runs the whole server, and a Pi 3 B+ runs a camera.

## What you get

- **Ad blocking for the whole network**, with Pi-hole and a DNS resolver that runs on the Pi.
- **HTTPS and one login.** Traefik serves every service under your domain, and Kanidm holds the accounts.
- **Access from anywhere** over a NetBird mesh that you host yourself.
- **Apps** such as Vaultwarden for passwords and Navidrome for music.
- **Monitoring** that sends a notification to your phone when something needs attention.
- **Encrypted backups** to a NAS every night, which a new card can be restored from.

Services answer only to the local network and the mesh. The NetBird server is the one exception, because devices have to be able to join from outside. Services that don't need the internet can't reach it, and an attempt to do so sends an alert.

[Services](docs/services.md) has the full list. You can leave out the ones you don't want.

## First run

You need a Raspberry Pi 4, a domain on Cloudflare, a 1Password vault for the secrets, and a computer with [uv](https://docs.astral.sh/uv/) to deploy from.

```sh
cp group_data/all.example.py group_data/all.py    # network, domain and services
cp inventory.example.py inventory.py              # the Pi's address and user
uv sync
uv run pyinfra inventory.py deploy.py --limit raspi
```

> [!WARNING]
> The deploy turns off password logins over ssh and admits only the user named in `files/sshd_config`. Put your username there first, or you will be locked out.

[Setup](docs/setup.md) covers the rest, including the secrets to create, the router's settings and why a new server is deployed more than once.

## Documentation

- [Setup](docs/setup.md) takes a blank card to a running server.
- [Services](docs/services.md) lists what runs, at which address, and what protects it.
- [Deploys and updates](docs/operations.md) covers day-to-day changes.
- [Accounts and sign-in](docs/accounts.md) explains how to add people and how to recover a lost login.
- [Remote access](docs/remote-access.md) covers NetBird, the router and dynamic DNS.
- [Secrets](docs/secrets.md) lists every item in the vault.
- [Backups](docs/backups.md) explains how to restore a file or a whole server.
- [Security](docs/security.md) describes what limits each service, and the alerts.
- [CLAUDE.md](CLAUDE.md) is for changing the code, such as adding a service.

[keel](https://github.com/eetu/keel) is the successor. It does the same job with an operating system image and Pulumi, and boards move to it one at a time.
