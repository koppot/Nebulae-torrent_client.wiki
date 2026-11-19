# Settings — Web UI

The **Web UI** tab enables a built-in web interface that lets you manage torrents from any browser on your network.

![Settings Web UI tab](screenshots/settings-webui.png)

---

## Web User Interface (Remote Management)

| Setting | Description |
|---|---|
| **Enable Web User Interface (Remote Control)** | Enables the built-in HTTP web interface. When enabled, a web server starts on the configured address and port. |

---

## Access

| Setting | Description |
|---|---|
| **IP Address / Bind Address** | The IP address the web server listens on. Use `0.0.0.0` to accept connections from all interfaces, or a specific IP (e.g., `192.168.1.100`) to restrict access to one network. |
| **Port** | The TCP port the web server listens on. Default: `9091`. |

> [!CAUTION]
> Binding to `0.0.0.0` exposes the Web UI to your entire local network (and beyond if your firewall allows it). Always use authentication when the interface is accessible from more than localhost.

---

## Authentication

| Setting | Description |
|---|---|
| **Username** | Login username for the web interface. |
| **Password** | Login password for the web interface. |
| **Bypass authentication for clients on localhost** | Allows connections from `127.0.0.1` (the same machine) to skip the login prompt. Convenient when using the web UI only locally. |

> [!NOTE]
> The web interface communicates with the same Nebulae Core engine that Nebulae itself uses. Changes made through the web UI are reflected in the Nebulae desktop app immediately.

---

*Next: [Settings — Server](Settings-Server) · Previous: [Settings — RSS](Settings-RSS)*
