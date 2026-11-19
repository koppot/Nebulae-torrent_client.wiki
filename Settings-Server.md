# Settings — Server

The **Server** tab connects the Nebulae desktop app to a **Nebulae Server**: the Docker image `ghcr.io/koppot/nebulae-server` (powered by Nebulae Core) running on a NAS, home server or seedbox. See [Nebulae Server (Docker)](Nebulae-Server-Docker) for installation and the [full guide](https://github.com/koppot/Nebulae-torrent_client/blob/main/docs/nebulae-server.md).

---

## Nebulae Server Configuration

| Setting | Description |
|---|---|
| **Connect to a Nebulae Server (Transmission)** | Adds a **Server** tab next to **Manager** (the literal UI setting label is *Connect to a Nebulae Server (Transmission)*). The Manager tab keeps showing this computer's own torrents (powered by local Nebulae Core). No restart is needed. |
| **Server address** | Full URL of the bridge, including port (for example `http://tower.local:9174`). `https://` works behind a reverse proxy. |
| **API token** | The server's `NEBULAE_TOKEN`. Stored in the app's backend and never exposed to the interface. |

### Test connection

Click **Test connection**. A green "Connected" message confirms the handshake; a red message describes the failure (connection refused, timeout, authentication failed).

> [!NOTE]
> The bridge serves plain HTTP. Use a trusted LAN or VPN/tailnet, or put a TLS-terminating reverse proxy in front for external access. Never expose the API port to the internet unprotected.

### Behavior and limitations in Server mode

- The server downloads, seeds and stores; this computer does not.
- Add Torrent from the Server tab: leave the destination blank for the server default, or type a path **inside the container** (such as `/data/downloads/movies`).
- Not available for server torrents: rename (torrent, file, folder), exporting the `.torrent`, super-seeding, and playing or opening server files (there is no path mapping between server and desktop).
- ADC one-click deliveries follow the priority list under **BitTorrent → ADC One-Click Client Routing** (Local Nebulae Core / Remote server).

---

*Next: [Settings — Media](Settings-Media) · Previous: [Settings — Web UI](Settings-WebUI)*
