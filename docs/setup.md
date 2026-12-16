# Setup

Follow these steps to take a blank card to a running server. A new server takes three deploys, because some secrets exist only after the service that creates them has started.

## Before you start

You need:

- **A Raspberry Pi 4** with Raspberry Pi OS Lite (64-bit) on its card. In Raspberry Pi Imager, set the hostname, the username, your public ssh key and the WiFi before you flash it. The user has to be able to run `sudo` without a password.
- **A domain on Cloudflare**, with an API token that can edit its DNS records.
- **A computer to deploy from**, with [uv](https://docs.astral.sh/uv/).
- **1Password** and its [command line tool](https://developer.1password.com/docs/cli/). Turn on Settings → Developer → "Integrate with 1Password CLI" in the desktop app. [Bitwarden works too](secrets.md#use-bitwarden-instead).

> [!WARNING]
> Every deploy deletes the A records in the zone that point at the Pi's local address and don't belong to one of its services. Records that point anywhere else are left alone.

## 1. Configure

```sh
cp group_data/all.example.py group_data/all.py
cp inventory.example.py inventory.py
```

- **`group_data/all.py`** holds the network, the domain and the settings of every service. Comment out an app to leave it out. The blocks for the network, DNS, the proxy and sign-in are required.
- **`inventory.py`** holds each board's address, user and ssh key. If you have one board, delete the `raspo` block and `group_data/raspo.py`.

Both files are gitignored.

Two more places need your details:

- **`files/sshd_config`** names the user who may log in, in `AllowUsers` and again in `Match User`. Change both from `eetu` to your username.
- **`~/.ssh/config`** on your computer needs an entry called `raspi`. The deploy uses it to fetch the secrets that the server generates and save them to the vault.

  ```ssh-config
  Host raspi
      HostName 192.168.x.y
      User your_username
  ```

> [!CAUTION]
> Don't skip `files/sshd_config`. The first deploy turns off password logins and locks out every user who isn't named there. After that, you can only get back in with a screen and a keyboard, or by flashing the card again.

## 2. Create the secrets

Create a 1Password vault called `raspi`, and add the items that [Secrets](secrets.md#vault-items) marks as yours. Some of them stay empty, because the deploy fills them in.

## 3. Install the dependencies

```sh
uv sync
./install-hooks.sh
```

The second command adds a git hook that checks formatting before each commit. You need it only if you plan to change the code.

## 4. Deploy twice

```sh
uv run pyinfra inventory.py deploy.py --limit raspi
uv run pyinfra inventory.py deploy.py --limit raspi
```

1Password prompts you when the deploy starts. The first deploy starts every service, and Kanidm and NetBird generate their secrets. The second one hands those secrets to the services that use them, which turns on single sign-on and connects the Pi to the mesh.

## 5. Set up the router

- Hand out the Pi's address as the DNS server, in the DHCP settings.
- Forward TCP 443, UDP 3478 and UDP 51820 to the Pi, for NetBird.
- If you have IPv6, allow the same three ports to the Pi's IPv6 address. [The router and IPv6](remote-access.md#the-router-and-ipv6) has a script that does this and keeps it up to date.

## 6. Sign in and finish NetBird

1. [Set up your Kanidm account](accounts.md#set-up-an-account) with the link that the deploy saved to the vault.
2. Sign in at `https://netbird.yourdomain.com` with it, from the local network.
3. Open your user, create an access token, and paste it into the `pat` field of the `netbird` item in the vault.
4. Deploy once more.

The deploy uses your token once and then replaces it with a token of its own. NetBird ties each network to the person who first signed in, so no deploy can do this step for you. It isn't needed again unless you lose NetBird's data.

## Add a camera board

The example inventory has a second board, `raspo`, which runs only the camera software and reports to the same monitoring. What a board runs is decided by `FEATURES` in `group_data/<host>.py`. Deploy it on its own with `--limit raspo`.
