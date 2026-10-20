# The Main Window

Nebulae's main window is divided into three zones: the **title bar**, the **content area**, and the **status bar**.

> [!NOTE]
> Screenshots will be added here after UHD/UI changes are finalised.

---

## Title bar

The title bar is the top strip of the window. It is drag-to-move on desktop (clicking non-interactive areas drags the window).

### Navigation buttons (centre)

| Button | Action |
|---|---|
| **Media** (film icon) | Switch to the Media Center (optical cinema gallery) |
| **Manager** (list icon) | Switch to the Torrent Manager |

### Right-side controls

| Button | Tooltip | Notes |
|---|---|---|
| About (i) | *About this release* | Opens the app info & update popup |
| Help (?) | *Documentation & Keyboard Shortcuts* | Opens the in-app install guide |
| Settings (gear) | *Preferences & Torrent Engine Settings* | Opens the Settings modal |
| Minimize / Maximize / Close | Window controls | Close respects the **Close to Tray** setting |

---

## Toolbar (below title bar)

The toolbar appears only in **Torrent Manager** mode. It holds the primary torrent actions.

| Button | Keyboard | Action |
|---|---|---|
| **Add Torrent** (+ icon) | Cmd/Ctrl+O | Opens the Add Torrent modal |
| **Create** (file icon) | — | Opens the Torrent Creator |
| **Resume** (play icon) | — | Resumes the selected transfer |
| **Pause** (pause icon) | — | Pauses the selected transfer |
| **Delete** (trash icon) | — | Deletes the selected transfer (with optional data removal) |
| **Connectivity Doctor** (activity icon) | — | Runs automated port and network diagnostics |
| **VPN / Kill Switch** (shield icon) | — | Opens the VPN & Kill Switch Manager |
| **Tracker Dashboard** (ratio icon) | — | Opens Tracker Integration & Ratio Coach |
| **Compact** (minimize icon) | — | Switches to Compact Mini-Bar mode |

---

## Content area

### Torrent Manager view

The left section is the **transfer list** — a grid of all added torrents with columns for name, status, size, progress, download/upload speeds, ratio, and ETA.

- Click any row to select it and open its **detail panel** on the right.
- Right-click any row for the **context menu**.
- Drag the vertical divider between the list and the detail panel to resize both sections.

### Detail panel

The right panel shows details for the selected torrent across six tabs:

| Tab | What it shows |
|---|---|
| **General** | Name, save path, info hash, size, progress, tracker announce status, creator, comment, per-torrent speed controls |
| **Files** | Full file tree with size, progress per file, play button (for media files), rename controls; tree or flat view toggle |
| **Trackers** | List of all trackers with announce URL, last/next announce times, status, seed and peer counts; manual re-announce button per tracker |
| **Peers** | Live peer list with IP, client name, flags, download/upload speeds, and progress |
| **Speed** | Real-time download and upload speed graph |
| **Log** | Engine-reported log messages for the selected torrent |

---

## Status bar

The bottom strip shows live state across the whole application. See [Status Bar](Status-Bar) for a full description.

---

## Media Center view

Selecting **Media** in the title bar switches to the disc gallery. See [Media Center](Media-Center) for details.

---

*Next: [Adding Torrents](Adding-Torrents)*
