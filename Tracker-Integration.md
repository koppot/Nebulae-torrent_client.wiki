# Tracker Integration & Ratio Coach

Nebulae integrates directly with the **Asian DVD Club** tracker so you can monitor your ratio, upload/download totals, bonus points, and individual torrent seed-time requirements without visiting the site.

Open the dashboard by clicking the **Tracker** button (ratio icon) in the toolbar.

---

## Linking your account

When you open the Tracker Dashboard for the first time, you will see the **Link Tracker Passkey** panel.

1. Enter your **ADC username**.
2. Enter your **passkey** (found in your ADC profile — the same passkey used in your announce URLs).
3. Click **Link Account**.

Your passkey is stored securely in Nebulae's local database and is never sent outside the private ADC network.

---

## Dashboard — linked view

Once linked, the dashboard shows four summary stats at the top:

| Stat | What it shows |
|---|---|
| **Ratio** | Your current upload/download ratio |
| **Uploaded** | Total bytes uploaded to ADC |
| **Downloaded** | Total bytes downloaded from ADC |
| **Bonus Points** | BP accumulated from seeding |

### Seed-time records

Below the summary, a list shows each torrent's seed-time progress. For each torrent you will see:

- The torrent name.
- How many hours you have seeded it so far.
- The required seeding duration.
- A progress bar showing how close you are to satisfying the seed-time requirement.

---

## Notes

- The dashboard polls the ADC API over the private Tailnet SOCKS route. Ratio data is only as current as the last completed poll.
- If the Tailnet is not connected, the dashboard may show stale or unavailable data.
- Seed-time requirements are set by ADC tracker rules and may vary per torrent category.

---

*Next: [Connectivity Doctor](Connectivity-Doctor)*
