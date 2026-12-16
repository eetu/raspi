# Security

The services share one small computer, so the setup limits what each of them can reach, and tells you when one tries to go further.

## Who can reach a service

Traefik accepts requests only from the local network and the NetBird mesh. Names in `TRAEFIK["public_hosts"]` are exempt, and the example configuration has only NetBird's. Port 443 is open to the internet for NetBird's sake, so any name you add becomes public at once.

Most services also ask for a sign-in, as the [list of services](services.md) shows.

## What a service can change

Services that run as programs on the Pi, such as Traefik, Syncthing and Yarr, can write only to their data folders. systemd gives them a read-only view of the rest of the system, hides home folders and gives each one a private `/tmp`. Syncthing can also use the folders it synchronises.

> [!IMPORTANT]
> The limit is on writing, not on reading. Most of these programs run as root, so one that is broken into could read other services' data and the files in `/etc/secrets`.

Containers have access only to the folders that are mounted into them.

## What a service can connect to

Services that don't need the internet are blocked from it by the firewall. If a new version of one tries to send something out, the connection fails and you get an alert. The blocked services can still use the local network and the mesh.

| | Services |
|---|---|
| Blocked | Beszel, chat, chat-mcp, dice, Navidrome, nib, ntfy, oauth2-proxy, ocular, party and its transcoder, raspi-dashboard, represent, Scribe, supersaw, Syncthing, tracker, VuIO, zot |
| Not blocked | Gatus, Halo, Kanidm, Memos, NetBird, Pi-hole, Scribe's shelf and shim, Traefik, Trivy, Unbound, Vaultwarden, Yarr, and the jobs for dynamic DNS and the solar forecast |

VuIO and Syncthing can also send the broadcasts they use to find other devices. Syncthing therefore syncs only with devices on the local network or the mesh.

The list is `RESTRICTED` in `tasks/network_restrict.py`.

## Alerts

Alerts go to the `raspi-alerts` topic in [ntfy](services.md#get-notifications-on-a-phone).

| Alert | When |
|---|---|
| A blocked service tried to connect to the internet | Checked every 15 minutes |
| A container has a serious vulnerability | Scanned on Mondays and Thursdays, from 02:00 |
| A new version of Traefik or NetBird is out | Checked daily |
| The weekly backup clean-up failed | When it happens |

### Blocked connections

The alert names the service, the number of packets and the address. Either an update has added a connection you should look into, or the service has a good reason and the rule is too strict. The kernel log has every attempt, marked with `BREACH:<service>:`.

### Vulnerabilities

Trivy looks for high and critical vulnerabilities in the containers that are running, and sends one notification for each image that has any. To scan now, run this on the Pi:

```sh
sudo /usr/local/bin/trivy-cve-scan.sh
```

The button on raspi-dashboard does the same. To look at one image, run `trivy image <image>`. The last result is in `/var/lib/trivy/last-scan.json`.
