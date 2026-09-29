# Linux and Docker

*For: running it on a home server, NAS, Raspberry Pi 4/5 (64-bit) or VPS.*

There's no window or tray icon on Linux. You get the console and the web dashboard; everything else is the same.

## From the zip

1. Download `nocat.farm-v<version>_linux-x64.zip` (Intel/AMD) or `nocat.farm-v<version>_linux-arm64.zip` (Raspberry
   Pi, ARM servers) from [Releases](https://github.com/VisaHolder/nocatfarm/releases/latest).
2. Unzip it into its own folder and start it:

   ```
   unzip nocat.farm-v<version>_linux-x64.zip -d nocatfarm
   cd nocatfarm
   ./nocatFarm
   ```

   If it says *permission denied*, run `chmod +x nocatFarm` once.

No .NET to install. It prints the dashboard address. To use the dashboard from another device, set a password and
open it up (see [Using the dashboard from another device](Dashboard#using-the-dashboard-from-another-device)).

**As a service** (systemd, with the folder at `/opt/nocatfarm`):

```ini
[Unit]
Description=nocat.farm
After=network-online.target
Wants=network-online.target

[Service]
User=youruser
WorkingDirectory=/opt/nocatfarm
ExecStart=/opt/nocatfarm/nocatFarm
Restart=on-failure
TimeoutStopSec=60

[Install]
WantedBy=multi-user.target
```

`systemctl stop nocatfarm` signs every account out cleanly first. The log is in the journal
(`journalctl -u nocatfarm -f`). Type commands in the dashboard's Console tab, where Steam Guard prompts appear too.

**Updating.** It tells you when a new version is out, but doesn't update itself on Linux. Stop it, unzip the new zip
over the folder (`unzip -o`), and start it again. `config/` and `logs/` aren't in the zip, so they're kept.

**Saved logins** are encrypted with a key in `config/state/secret.key`, readable only by your user. Back up the whole
`config` folder together. A config folder from Windows works, but each account signs in once more, because Windows
ties saved logins to your Windows user.

**Discord profile card** works with the Discord desktop app on the same desktop. On a server or in Docker there's no
Discord app, so it stays off.

## Docker

```
git clone https://github.com/VisaHolder/nocatfarm.git
cd nocatfarm
cp docker-compose.example.yml docker-compose.yml
mkdir -p config logs
echo 'NOCATFARM_WEB_PASSWORD=something-long-and-your-own' > .env
docker compose up -d --build
```

Open `http://localhost:7242` and sign in with that password. Add accounts there - the Steam Guard code or QR scan
is asked for on the page.

The example compose file is commented line by line. The main points:

- **Your data** is in `./config` and `./logs` (inside the container, `/data/config` and `/data/logs`). Rebuilding
  keeps them.
- **A password is required.** Compose won't start without `NOCATFARM_WEB_PASSWORD`.
- **Port 7242 on this machine only.** Change `"127.0.0.1:7242:7242"` to `"7242:7242"` to reach it from other
  devices.
- **`TZ`** - your time zone. Human mode's day and the daily summary follow it.
- **`hostname`** - the device name Steam shows. Without it, it changes on every re-create.
- **`user: "1000:1000"`** - must match the owner of `./config` and `./logs` (`id -u`, `id -g`). If the log says it
  can't write to `/data/config`, fix this - or remove the line and run `sudo chown -R 1654:1654 config logs`.
- **`stop_grace_period: 1m`** - `docker compose down` signs every account out cleanly first.

Commands: the dashboard's Console tab, or `docker attach nocatfarm` (Ctrl+P then Ctrl+Q to detach). Log:
`docker compose logs -f`. Plugins: uncomment the `./plugins:/data/plugins` line.

**Updating:** `git pull`, then `docker compose up -d --build`. It doesn't update itself in Docker.

**Other CPUs:** the image builds for amd64 and arm64 from the same Dockerfile:
`docker buildx build --platform linux/amd64,linux/arm64 -t nocatfarm .`

## On a VPS (a rented server)

*For: running it 24/7 without leaving your own PC on.*

A VPS is a small Linux computer you rent by the month from a hosting company. nocat.farm runs happily on the cheapest
ones: **1 CPU and 1 GB of memory** is plenty for a handful of accounts. Pick **Ubuntu 24.04** (64-bit) when it asks.
Intel/AMD or ARM both work.

**1. Get in.** The host gives you an address and a password or key. From your PC (Windows Terminal works):

```
ssh root@your.server.address
```

**2. Install Docker and start nocat.farm** - paste these one at a time:

```
curl -fsSL https://get.docker.com | sh
git clone https://github.com/VisaHolder/nocatfarm.git
cd nocatfarm
cp docker-compose.example.yml docker-compose.yml
mkdir -p config logs && chown -R 1000:1000 config logs
echo 'NOCATFARM_WEB_PASSWORD=pick-a-long-password-you-use-nowhere-else' > .env
docker compose up -d --build
```

It keeps running after you log out, and starts again by itself when the server restarts.

**3. Open the dashboard.** The safest way leaves the dashboard closed to the internet: an **SSH tunnel** from your PC.

```
ssh -L 7242:127.0.0.1:7242 root@your.server.address
```

Keep that window open and go to `http://localhost:7242` on your PC. It's the server's dashboard, through the
encrypted SSH connection - nobody else can reach it.

Want it on your phone, or without a tunnel? Two options:

- **Open the port:** in `docker-compose.yml` change `"127.0.0.1:7242:7242"` to `"7242:7242"`, run
  `docker compose up -d`, and allow it in the server's firewall (`ufw allow 7242/tcp` on Ubuntu). Then it's
  `http://your.server.address:7242`. It's plain http, so the long password matters - five wrong tries lock that
  address out for an hour.
- **HTTPS with your own domain:** point a domain at the server and put [Caddy](https://caddyserver.com) in front.
  It gets the certificate by itself. A `Caddyfile` of two lines does it:

  ```
  farm.yourdomain.com
  reverse_proxy 127.0.0.1:7242
  ```

**4. Add your accounts** in the dashboard, same as on a PC. The Steam Guard code - or the QR scan with the Steam
app - is asked for right on the page. Already have nocat.farm on your PC? Stop it there, copy its `config` folder into
the server's `nocatfarm/config` (with `scp -r`), and start it - each account signs in once more, because Windows ties
saved logins to your Windows user.

**Good to know**

- **Steam sees the server's location.** Signing in from a data centre in another city or country is normal for an
  idler, but the first sign-in may ask for Steam Guard, and your account's recent-logins list shows the server. For
  an account you also play on, a server near you looks most natural.
- **Only one copy per account.** Don't run the same account on your PC and the server at the same time - they keep
  signing each other out.
- **Updating:** `cd nocatfarm && git pull && docker compose up -d --build`.
- **Backups:** the `config` folder is everything. `scp -r root@your.server.address:nocatfarm/config .` copies it home.
- **Commands and the log:** the dashboard's Console and Log tabs, or `docker compose logs -f` on the server.
