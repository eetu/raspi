# Remote access

NetBird connects your devices and the Pi in a private network, and a device on it can use every service as if it were at home. The Pi runs the NetBird server, so no third party is involved.

`netbird.yourdomain.com` is the only address that the internet can reach. The sign-in page at `idm.` isn't open to the internet, which affects how a device joins.

## Add a device

Install the [NetBird app](https://docs.netbird.io), and set `https://netbird.yourdomain.com` as its management server.

- **At home**, run `netbird up` and sign in with Kanidm. The device then belongs to you, and it keeps working away from home.
- **Away from home**, use a setup key, because the sign-in page can't be reached from there. The keys are in the `netbird` item in the vault, as `setup_key_<name>`.

On a network you don't trust, you can send all of a device's traffic through home:

```sh
netbird routes select secure-all-traffic
```

Leave `peer_login_expiration_enabled` off in `NETBIRD["account_settings"]`. With it on, a device has to sign in again from time to time, and one that is away from home when that happens can't get back in.

Deploy at least once a month. NetBird's keys and tokens expire after 365 days, and the deploy renews them during their last 30.

## The public address

The Pi checks its public addresses every five minutes and updates `netbird.yourdomain.com` on Cloudflare when they change. If your connection has no public IPv4 address of its own, set `NETBIRD["public_ipv4"] = False`, and only the IPv6 record is kept.

## The router and IPv6

The router has to let TCP 443, UDP 3478 and UDP 51820 through to the Pi. UDP 51820 lets devices connect to the Pi directly. Without it they still connect, but all their traffic goes through a slower relay.

For IPv4, set up port forwarding once. IPv6 has no port forwarding, so the router's firewall has to allow the Pi's address instead, and that address changes whenever the provider hands out a new prefix. On an Asus router, the Pi can update the firewall itself.

The script has been tested on Asus routers with the stock firmware. Another router may work if it has ssh, persistent scripts in `/jffs` and `ip6tables`. If you don't use the script, remove `router_user` and `router_ssh_port` from `NETWORK` in `group_data/all.py`.

1. Turn on ssh in the router's settings, for the local network only.
2. Set the router's IPv6 mode to **Native**. With Passthrough, the Pi may never get an address that it can publish.
3. Copy the example script, and set `PI_MAC` in the copy to the Pi's MAC address, which `ip link show eth0` prints on the Pi:

   ```sh
   cd files
   cp router-update-netbird-firewall.sh.example router-update-netbird-firewall.sh
   ```

4. Copy the script to the router:

   ```sh
   scp router-update-netbird-firewall.sh USER@ROUTER:/jffs/scripts/update-netbird-firewall.sh
   ssh USER@ROUTER chmod +x /jffs/scripts/update-netbird-firewall.sh
   ```

5. Create an ssh key item called `asus-router` in the vault.
6. Add its public key to the router under Administration → System, with this in front of it. The key can then run the script and nothing else:

   ```text
   command="/jffs/scripts/update-netbird-firewall.sh",no-port-forwarding,no-X11-forwarding,no-agent-forwarding ssh-ed25519 AAAA... raspi-ddns
   ```

7. Set the router's ssh user and port in `group_data/all.py`, and deploy:

   ```python
   NETWORK = {
       ...
       "router_user": "your-username",
       "router_ssh_port": 22,
   }
   ```

The router loses the rules when it restarts or rebuilds its firewall. The Pi puts them back within five minutes, and until then nothing gets in over IPv6.
