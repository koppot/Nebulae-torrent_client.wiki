# Torrent Context Menu

Right-clicking any row in the transfer list opens the context menu. All actions apply to that single torrent.

---

## Menu items

| Item | Description |
|---|---|
| **Resume** | Start or resume the torrent |
| **Pause** | Pause the torrent (keeps it in the list; no data is lost) |
| **Rename…** | Rename the torrent's root folder on disk. Only available on the embedded Transmission engine; not available when connected to a Nebulae Server. |
| **Move to Folder…** | Opens a folder picker to move the torrent's data to a new location |
| **Force Recheck** | Verifies the integrity of all downloaded pieces against the torrent hash and repairs any corrupt data |
| **Reannounce** | Sends an immediate announce to all trackers for this torrent |
| **Copy Info Hash** | Copies the torrent's info hash to the clipboard |
| **Show in Finder** | Reveals the torrent's data folder in Finder (macOS) or File Explorer (Windows) |
| **Save Torrent File As…** | Opens a save dialog to export the `.torrent` metadata file to a location you choose |
| **Set Speed Limits…** | Opens a small editor to set per-torrent download speed, upload speed, and ratio caps |
| **Toggle Sequential Download** | (Visible only for downloading torrents) Switches between sequential and random piece selection for this torrent |

---

## Notes

- **Rename** and **Move to Folder** are local operations performed by Nebulae's backend. The torrent is automatically updated to point to the new path.
- **Force Recheck** is useful after an unexpected shutdown, a file copy from another source, or suspected disk corruption.
- **Set Speed Limits** overrides the global session limits only for this torrent. Setting 0 means "use global default."

---

*Next: [Compact Mini-Bar Mode](Compact-Mini-Bar)*
