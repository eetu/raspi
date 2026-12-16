# Backups

Every night the Pi saves the services' data to the NAS with [restic](https://restic.net), which encrypts it and stores only what changed. Music, books and films aren't included, because they are on the NAS already.

> [!CAUTION]
> The backups are encrypted with the password on the `restic` item in the vault. If you lose it, every backup is unreadable.

| Job | When | What it does |
|---|---|---|
| Backup | Daily 03:30, plus up to 15 minutes | Saves the data, and stops keeping backups beyond 7 daily, 4 weekly and 6 monthly ones |
| Clean-up | Sunday 04:30, plus up to 30 minutes | Frees the space of old backups, and checks 5% of the data for damage |

A normal backup takes about 15 seconds and 150 MB of memory. If the clean-up fails, you get a notification. A failed backup doesn't send one, so check it now and then with `systemctl status raspi-backup`.

> [!WARNING]
> If a backup is still running when the clean-up starts, the clean-up stops it. That is unlikely with a normal backup, but the first one can take much longer, so don't let it run into Sunday's clean-up.

## Choose what is saved

`RESTIC` in `group_data/all.py` holds the folders, the exceptions and the schedule. A folder that doesn't exist is skipped without a message, so check the list when you add a service.

The example list leaves out two folders that you may want to add, `/var/lib/halo` for Halo's history and `/var/lib/beszel-hub` for Beszel's.

The backups go to the `backups` share in `CIFS`. Remove the `RESTIC` block to turn them off.

## Restore one service

Find the backup on the Pi, and restore it to a separate folder:

```sh
sudo bash -c 'set -a; . /etc/secrets/restic.env; restic snapshots'
sudo bash -c 'set -a; . /etc/secrets/restic.env; restic restore <id> --target /var/tmp/restored'
```

Stop the service, copy what you need from `/var/tmp/restored` and start the service again. Don't restore to `/tmp`, which is held in memory and has room for 32 MB.

`restic stats` works the same way. For work that needs more memory than the Pi has, mount the share on your computer and run restic there with the password from the vault.

## Restore a whole server

Use this after you have put a fresh system on the card. Follow [Setup](setup.md) with the `group_data/all.py` and the vault you already have, but start the first deploy like this:

```sh
RESTORE=true uv run pyinfra inventory.py deploy.py --limit raspi
```

The deploy then copies the latest backup into place before it starts the apps. Pi-hole, Unbound and Traefik are already running by then, so restart the Pi once the deploy has finished.

If you leave out `RESTORE=true`, the deploy asks whether to restore when the Pi is empty and it can reach the backups. A new card usually can't reach them that early, so don't rely on the question.

> [!CAUTION]
> Use `RESTORE=true` only on a freshly flashed Pi. On a server that has never been restored, it replaces the live data with the last backup.

A Pi that has been restored once isn't restored again, because `/var/lib/.restic-restored` records it. Delete that file if you need to repeat the restore.
