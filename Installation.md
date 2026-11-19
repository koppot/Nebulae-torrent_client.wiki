# Installation

Nebulae is distributed as a self-contained native application. Nebulae desktop packages include Nebulae Core and Nebulae Cinema. You do not need to install Transmission or VLC separately.

---

## Download

| Platform | File |
|---|---|
| macOS Apple Silicon (M1–M5) | `Nebulae-macOS-arm64.dmg` |
| macOS Intel (x86_64) | `Nebulae-macOS-x64.dmg` |
| Windows 10 / 11 (64-bit) | `Nebulae-Setup-x64.exe` |

---

## macOS (Apple Silicon)

1. Double-click `Nebulae-macOS-arm64.dmg`.
2. Drag **Nebulae.app** to **Applications**.
3. Launch Nebulae from Applications or Launchpad.

### Gatekeeper prompt

Because Nebulae is not notarised by Apple, macOS may block the first launch:

- **Option A (recommended):** Right-click **Nebulae.app** in Applications → **Open** → click **Open** in the dialog.
- **Option B (Terminal):**
  ```
  xattr -cr /Applications/Nebulae.app
  ```

---

## macOS (Intel)

Same steps as above, using `Nebulae-macOS-x64.dmg`.

---

## Windows

1. Run `Nebulae-Setup-x64.exe`.
2. If **Windows SmartScreen** shows "Windows protected your PC":  
   Click **More info** → **Run anyway**.
3. On first launch, accept the Windows Firewall prompt for Private networks.

---

## Internal storage locations

Nebulae keeps all application data — databases, engine state, logs, Tailscale state — strictly inside:

| Platform | Path |
|---|---|
| macOS | `~/Library/Application Support/Nebulae/internal/` |
| Windows | `%LOCALAPPDATA%\Nebulae\internal\` |

Your torrent download files are stored in whatever **Download Directory** you choose in Settings → Downloads.

---

## Uninstalling

Delete the app bundle (macOS) or use Add/Remove Programs (Windows). To also remove all state, delete the internal storage folder listed above.

---

*Next: [First Launch & Enrollment](First-Launch)*
