# Settings — RSS

The **RSS** tab configures how Nebulae fetches and processes RSS torrent feeds.

![Settings RSS tab](screenshots/settings-rss.png)

---

## RSS Reader

| Setting | Description |
|---|---|
| **Fetch feeds automatically** | When enabled, Nebulae polls all configured RSS feeds in the background at the interval below. When disabled, feeds only refresh when you manually trigger a refresh. |
| **Feeds refresh interval (minutes)** | How often each feed is re-fetched. Minimum recommended: `30` minutes to avoid being rate-limited by feed providers. |
| **Maximum articles per feed** | The maximum number of articles (episodes/releases) stored per feed. Older articles are discarded when this limit is exceeded. |

> [!TIP]
> For active release groups that publish many items per day, increase the articles-per-feed limit so no releases are missed between refresh cycles.

---

## RSS Torrent Auto-Downloader

| Setting | Description |
|---|---|
| **Enable automatic torrent downloading from RSS feeds** | Activates the auto-downloader engine. When enabled, smart episode filters, must-contain keywords, and category assignments are evaluated against incoming articles; matching torrents are added automatically. |

> [!NOTE]
> The auto-downloader rules themselves are managed in the RSS feed manager panel, not in these settings. This toggle is a global on/off switch. Disabling it pauses all automatic additions without deleting your rules.

---

*Next: [Settings — Web UI](Settings-WebUI) · Previous: [Settings — BitTorrent](Settings-BitTorrent)*
