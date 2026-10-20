# Status Bar

The status bar is the thin strip at the very bottom of the main window. It is always visible and provides a real-time overview of connection state, port status, and transfer speeds.

---

## Left section — Connectivity

### Port indicator

Shows whether your listening port is externally reachable.

| Indicator | Meaning |
|---|---|
| Green dot | Port is open and verified reachable from outside |
| Amber dot | Port is not verified (check runs every 10 minutes; click to open Connectivity Doctor) |

### Tailnet indicator

Shows the state of the embedded Tailscale private mesh.

| Indicator | Meaning |
|---|---|
| White **Tailnet** text, bright dot | Connected to the tailnet |
| + *ADC host verified reachable* (green dot) | Private route to ADC confirmed; traffic is routing through the mesh |
| + *ADC host offline* (amber dot) | Tailnet connected, but ADC host is not reachable on the private route |
| + *ADC unavailable* (amber dim dot) | Tailnet connected but no ADC peer node is visible |
| + *ADC unverified* (grey text) | Tailnet connected; probe result not yet available |
| Dim / no Tailnet text | Not connected to the tailnet |

> [!NOTE]
> The "ADC host verified reachable" state confirms that a probe request succeeded through the private SOCKS route and that route carried the traffic. "ADC host offline" means the probe failed — it does not necessarily indicate the ADC server is down, it may mean the local routing is not yet configured correctly.

### VPN indicator

Shows the state of the optional external VPN profile (configured in the VPN & Kill Switch Manager).

| Indicator | Meaning |
|---|---|
| IP address shown | VPN is active on the configured interface |
| *disconnected* | A VPN profile is configured but not connected |
| *not configured* | No VPN profile has been set up |

---

## Right section — Speeds and mode indicators

- **↓ speed** — aggregate download speed across all active torrents.
- **↑ speed** — aggregate upload speed across all active torrents.
- Mode badges may appear here (e.g. **Turtle** when Alternative Rate Limits are active, **Seq** on individual torrents in the transfer list).

---

*Next: [Tracker Integration & Ratio Coach](Tracker-Integration)*
