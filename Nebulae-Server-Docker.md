# Nebulae Server (Docker)

Nebulae Server is a complete headless deployment powered by Nebulae Core, Nebulae's bundled torrent engine. The Docker image includes the required server components; no separate torrent-engine installation is needed. Control it from the Nebulae desktop app's **Server** tab.

> **Full guide:** [docs/nebulae-server.md](https://github.com/koppot/Nebulae-torrent_client/blob/main/docs/nebulae-server.md) is the single authoritative document (architecture, Compose, every platform, security, trackers, troubleshooting). This page is a summary.

## How it fits together

- Inside the container, **Nebulae Core** handles downloads and seeding. **Nebulae Server** provides the authenticated API on port 9174 (bearer-token protected) used by the desktop client. Both components are included and started automatically.
- The **desktop app** is a remote control. **Manager** tab = this computer's own torrents; **Server** tab = the server's torrents. Closing the app does not stop the server.
- In Server mode renaming, `.torrent` export, super-seeding and playback of server files are not available, and there is no path mapping: server paths are paths inside the container.
- "Activation" just means enabling and filling in *Settings → Server*; there is no license or account.

## Quick start

Image: `ghcr.io/koppot/nebulae-server:0.2.8` (**linux/amd64 only**; `:latest` currently points to the same build).

```bash
export NEBULAE_TOKEN="$(openssl rand -hex 32)"; echo "$NEBULAE_TOKEN"   # save it
docker run -d --name nebulae-server --restart unless-stopped --platform linux/amd64 \
  -e NEBULAE_TOKEN="$NEBULAE_TOKEN" -p 9174:9174 -p 51413:51413 -p 51413:51413/udp \
  -v nebulae-downloads:/data/downloads -v nebulae-config:/data/config -v nebulae-watch:/data/watch \
  ghcr.io/koppot/nebulae-server:0.2.8
curl -s -H "Authorization: Bearer $NEBULAE_TOKEN" http://localhost:9174/api/v1/status
```

Docker Compose, host folders with `PUID`/`PGID`, update/backup/rollback and removal without data loss are in the [full guide](https://github.com/koppot/Nebulae-torrent_client/blob/main/docs/nebulae-server.md#2-install-with-docker).

## Connect the desktop app (Windows, macOS, Linux)

1. **Settings → Server**.
2. Tick **Connect to a Nebulae Server (Transmission)** (the UI setting label in Settings → Server).
3. Address `http://<server-ip>:9174`, API token = your `NEBULAE_TOKEN`.
4. **Test connection**. A **Server** tab appears next to **Manager**; no restart.

See [Settings — Server](Settings-Server) for the settings reference.

## Safety in one paragraph

Keep port 9174 on your LAN or a VPN/tailnet, or put a TLS reverse proxy in front. Never publish port 9174 unprotected, and never expose port 9091 (internal engine RPC—container loopback only; do not expose). Forward only 51413 TCP+UDP. Private-tracker passkeys inside `.torrent` files are stored in the server's config volume: protect it and its backups, and do not run the same private torrent on desktop and server at once.

## Platforms

Linux, Windows Docker Desktop, macOS Docker Desktop and Unraid/NAS sections, with what was and was not verified, are in the [full guide](https://github.com/koppot/Nebulae-torrent_client/blob/main/docs/nebulae-server.md#3-platform-notes). The old Unraid template for the `:beta` rTorrent image must not be used with 0.2.8.

## Troubleshooting

Connection refused, timeout, wrong URL, 401, permissions, lost torrents, "No space left on device", stalled torrents, tracker rejection, closed or partial ports and wrong-engine adds: [troubleshooting table](https://github.com/koppot/Nebulae-torrent_client/blob/main/docs/nebulae-server.md#8-troubleshooting).

---

*Release: [v0.2.8](https://github.com/koppot/Nebulae-torrent_client/releases/tag/v0.2.8) · Image: [ghcr.io/koppot/nebulae-server](https://github.com/users/koppot/packages/container/package/nebulae-server)*
