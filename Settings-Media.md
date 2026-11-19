# Settings — Media

The **Media** tab shows the status of Nebulae Cinema — Nebulae's integrated optical-disc cinema system — which playback runtime is detected, what disc formats it supports, and whether BD-J Java menus are available.

![Settings Media tab](screenshots/settings-media.png)

---

## Optical Disc Cinema & Media Player

Playback runs inside Nebulae using Nebulae Cinema, the integrated media and disc playback system. It supports:

- DVD menus (`VIDEO_TS` folder, `.iso` image)
- Blu-ray menus (`BDMV` folder, `.iso` image)
- Automatic high-quality deinterlacing

Video renders in Nebulae's own player window with its own transport controls.

### Re-probe Player

Click **Re-probe Player** to force Nebulae to re-scan for a compatible player runtime.

---

## Detected Disc Player Card

| Indicator | Description |
|---|---|
| **Detected Disc Player** (badge) | `Embedded (In-App)` — Nebulae Cinema is active. `VLC Not Found` — fallback badge if external player discovery is used. |
| **Player Name** | The product name of the detected playback system (e.g., bundled runtime or external player). |
| **Binary Location** | The absolute path to the player runtime or binary on disk. |

> [!TIP]
> Nebulae desktop packages include Nebulae Cinema; you do not need to install VLC separately. If an external player is configured, verify its install location and click **Re-probe Player**.

---

## Disc Format & Menu Capabilities

| Capability | Description |
|---|---|
| **DVD Menus (dvdnav)** | `SUPPORTED` — Runtime includes `dvdnav` and renders interactive DVD main and chapter menus. `UNAVAILABLE` — disc titles can still play but menus are not available. |
| **Blu-ray Menus (libbluray)** | `SUPPORTED` — Runtime includes `libbluray` and renders BDMV title/playlist navigation. `UNAVAILABLE` — titles may still play using fallback playlist mode. |

---

## BD-J Interactive Java Menus

Modern Blu-ray and UHD discs use **BD-J** (Blu-ray Disc Java) for animated, interactive menus.

| Status | Meaning |
|---|---|
| **JVM ACTIVE** | A Java Runtime Environment was detected at `JAVA_HOME`. Full interactive BD-J menus and extras are enabled. |
| **LIMITED (NO JVM)** | No JRE found. Standard playlist and title navigation works cleanly; advanced animated BD-J menus are limited or unavailable. |

> [!NOTE]
> To enable BD-J menus, install a Java Runtime Environment (JDK or JRE 11+) and ensure `JAVA_HOME` is set correctly in your environment. After installing, re-probe the player.

---

## AACS & Commercial Disc Limitation

> [!CAUTION]
> Nebulae supports **unprotected** raw optical disc structures and community home rips only. Commercial pressed discs with active AACS or BD+ encryption require prior decryption by a separate tool. Nebulae contains zero DRM circumvention tools or decryption keys.

---

*Next: [Settings — Advanced](Settings-Advanced) · Previous: [Settings — Server](Settings-Server)*
