# Settings — Speed

The **Speed** tab controls download and upload rate limits, the **Turtle Mode** alternative-rate schedule, and which protocol overheads count toward the limits.

![Settings Speed tab](screenshots/settings-speed.png)

---

## Global Rate Limits (KiB/s, 0 = Unlimited)

| Setting | Description |
|---|---|
| **Maximum Download Rate** | Global download cap in KiB/s. Set to `0` for unlimited. |
| **Maximum Upload Rate** | Global upload cap in KiB/s. Set to `0` for unlimited. |

> [!TIP]
> Leaving upload at `0` (unlimited) maximizes seeding throughput. If your connection is saturated and browsing suffers, set upload to roughly 80% of your ISP's upload tier.

These limits take effect immediately when you save settings — the engine does not need to restart.

---

## Alternative Rate Limits (Turtle Mode & Scheduling)

Turtle Mode applies a secondary, lower set of speed limits on demand or on a schedule — useful for reducing bandwidth consumption during peak hours or while gaming.

### Enabling Turtle Mode

Toggle the **Active** switch at the top of this section to enable Turtle Mode immediately. You can also toggle it from the compact mini-bar at the bottom of the main window.

| Setting | Description |
|---|---|
| **Alternative Download Limit** | Download cap (KiB/s) when Turtle Mode is active. |
| **Alternative Upload Limit** | Upload cap (KiB/s) when Turtle Mode is active. |

### Scheduling

| Setting | Description |
|---|---|
| **Schedule Alternative Rate Limits** | Automatically activates Turtle Mode between the times below. |
| **From** | Time of day to start Turtle Mode (HH:MM, 24-hour). |
| **To** | Time of day to stop Turtle Mode (HH:MM, 24-hour). |
| **Days** | Days on which the schedule applies: `Every day`, `Weekdays`, or `Weekends`. |

> [!NOTE]
> The schedule uses the local system clock. If the "From" time is later in the day than "To", the schedule wraps midnight (i.e., active from 23:00 to 07:00 means active overnight).

---

## Rate Limit Settings

These checkboxes control which types of traffic count toward the global rate limits above.

| Setting | Description |
|---|---|
| **Apply rate limit to μTP protocol** | Counts μTP (Micro Transport Protocol) traffic against the rate caps. Enabled by default for fairness. |
| **Apply rate limit to transport overhead** | Counts TCP/IP header overhead against the rate caps (usually a small fraction of total bandwidth). |
| **Apply rate limit to peers on LAN** | Extends rate caps to local-network peers. Disable to allow full-speed transfers to peers on the same LAN. |

---

*Next: [Settings — BitTorrent](Settings-BitTorrent) · Previous: [Settings — Connection](Settings-Connection)*
