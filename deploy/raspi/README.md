# Raspberry Pi deployment (with Cloudflared)

This folder contains templates and step-by-step instructions to run Pokémon Showdown on a Raspberry Pi and expose it securely on the internet using a Cloudflare Tunnel (cloudflared).

## Overview
- Pokémon Showdown runs locally on the Pi on an unencrypted port (default 8000, bound to 127.0.0.1).
- Cloudflared terminates HTTPS at Cloudflare’s edge and forwards traffic through the tunnel to `http://127.0.0.1:8000` on your Pi.
- WebSockets are fully supported by cloudflared.

## Prerequisites
- Raspberry Pi OS (Debian-based) with systemd.
- Node.js 18 or newer installed on the Pi (Node 20 LTS recommended).
- A Cloudflare account with a domain you control (DNS managed by Cloudflare).

## 1) Prepare the Pi
1) SSH into your Pi and install dependencies:
   - Node.js: use NodeSource or nvm. Example (NodeSource):
     - curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
     - sudo apt-get install -y nodejs
   - git and build tools if missing:
     - sudo apt-get update && sudo apt-get install -y git build-essential
2) Choose an install path on the Pi, e.g. `/opt/pokemon-showdown` (or use your home):
   - sudo mkdir -p /opt/pokemon-showdown
   - sudo chown -R "$USER":"$USER" /opt/pokemon-showdown
3) Clone this repository on the Pi and install:
   - cd /opt/pokemon-showdown
   - git clone https://github.com/smogon/pokemon-showdown.git .
   - npm ci
   - npm run build

## 2) Configure Pokémon Showdown
1) In the repo directory on the Pi, copy the sample config and edit:
   - cp config/config-example.js config/config.js
2) Recommended minimum changes in `config/config.js`:
   - `exports.port = 8000;`
   - `exports.bindaddress = '127.0.0.1';`  (listen only locally; cloudflared will connect)
   - `exports.proxyip = '127.0.0.1';`      (trust cloudflared on loopback so real IPs are used)
   - `exports.ssl = null;`                 (SSL handled by Cloudflare)
   - Optional: set `serverid`, `loginserver`, etc., to defaults unless you know you need custom values.

## 3) Install cloudflared (on the Pi)
1) Install cloudflared from Cloudflare (ARM package):
   - curl -fsSL https://pkg.cloudflare.com/install.sh | sudo bash
   - sudo apt-get install -y cloudflared
2) Authenticate and create a tunnel:
   - cloudflared tunnel login
   - cloudflared tunnel create showdown
   The command prints a Tunnel UUID and creates credentials at `~/.cloudflared/<UUID>.json`.
3) Add DNS route for your hostname (replace ps.example.com and <UUID>):
   - cloudflared tunnel route dns <UUID> ps.example.com
4) Put a config at `~/.cloudflared/config.yml` (or `/etc/cloudflared/config.yml`) like the template in this folder. Minimal example:

```
tunnel: <UUID>
credentials-file: /home/<user>/.cloudflared/<UUID>.json

ingress:
  - hostname: ps.example.com
    service: http://127.0.0.1:8000
  - service: http_status:404
```

5) Test the tunnel (keep it foreground to see logs):
   - cloudflared tunnel run <UUID>
   Visit https://ps.example.com — you should see the PS landing page and WebSocket connections should work.

## 4) Install Pokémon Showdown as a service
1) Edit the template `pokemon-showdown.service` in this folder. Set:
   - `User=` to the user that owns the repo (e.g. `pi`)
   - `WorkingDirectory=` to your repo path (e.g. `/opt/pokemon-showdown`)
   - Optional: adjust `Environment=` if Node isn’t on PATH under systemd.
2) Install and enable the service:
   - sudo cp deploy/raspi/pokemon-showdown.service /etc/systemd/system/pokemon-showdown.service
   - sudo systemctl daemon-reload
   - sudo systemctl enable --now pokemon-showdown
3) Check logs:
   - sudo journalctl -u pokemon-showdown -f

## 5) Run cloudflared as a service (recommended)
You can use Cloudflare’s built-in installer:
- cloudflared service install
- Then edit `/etc/cloudflared/config.yml` to match your tunnel config (you can copy from the template above).
- Finally: `sudo systemctl enable --now cloudflared` and check logs with `sudo journalctl -u cloudflared -f`.

Alternatively, if you prefer to manage it yourself, you can create a systemd unit that runs `cloudflared tunnel run <UUID>`.

## 6) Quick smoke checks
- Local port: `curl -sS http://127.0.0.1:8000/ | head` should return HTML.
- Domain: `https://ps.example.com` should load, and the network tab should show successful WebSocket requests to `/showdown/`.
- Real client IPs: `whois` or server logs should reflect the visitor’s public IP, not `127.0.0.1` (thanks to `proxyip=127.0.0.1` and cf-connecting-ip).

## 7) Managing and updating
- Restart PS after config changes: `sudo systemctl restart pokemon-showdown`.
- Update the server:
  - cd /opt/pokemon-showdown
  - git pull
  - npm ci
  - npm run build
  - sudo systemctl restart pokemon-showdown
- Update cloudflared: `sudo apt-get update && sudo apt-get install -y cloudflared`.

## Notes
- If you need PS reachable on your LAN too, you can set `bindaddress = '0.0.0.0'`. If you do, consider a firewall to restrict direct access since TLS will be terminated at Cloudflare.
- If you use a reverse proxy other than cloudflared, ensure `proxyip` covers that proxy’s source addresses.
- Cloudflared automatically supports WebSockets; no extra flags are required.

---
This is a template. Adjust paths, usernames, and domains to your environment.
