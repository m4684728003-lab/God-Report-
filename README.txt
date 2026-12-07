GOD REPORT — MOBILE-FIRST UPDATE

WHAT'S INCLUDED
- index.html: mobile-friendly God Report tracker for the full 100 days
- manifest.webmanifest: Android install information
- service-worker.js: offline app shell and versioned updates
- icon-192.png and icon-512.png: app icons

MOBILE LAYOUT
- On phones, every 30-minute session appears as a compact card.
- Each card shows Focus, Obsession, Fast, Pain, Satisfaction and auto-calculated Combined.
- No horizontal table scrolling is needed on a phone.
- Scores 0–4 are red, 5–7 green, and 8–10 metallic gold with shimmer/glow.
- The small + / − difference is shown under the current score versus the previous session.
- The daily result appears only after all 36 sessions have complete scores.

DATA PRESERVATION — IMPORTANT
- This update keeps the original LocalStorage key exactly:
    god-report-data-v1
- Existing scores on the same phone, in the same browser and same GitHub Pages URL/origin, remain available.
- The app saves locally on this phone. It does not sync to another device or browser.
- A second on-device recovery copy is maintained automatically.
- Export JSON makes an independent backup. Save it somewhere safe regularly.
- Restore JSON merges the backup into current records; scores/days missing from the backup are kept.
- Clearing Chrome/site data, changing browser, or changing the published site origin can make local records unavailable. Export a JSON backup first.

PUBLISH THE UPDATE
1. On the phone, open the current God Report site and tap Export JSON first.
2. Download and extract the supplied ZIP on your computer or phone.
3. Open the SAME GitHub repository used by the current God Report site.
4. Replace these six files in the repository:
   index.html
   manifest.webmanifest
   service-worker.js
   icon-192.png
   icon-512.png
   README.txt
5. Commit the changes.
6. Open the SAME GitHub Pages URL on the same phone while online.
7. Refresh the page once, or close and reopen the installed app while online, so the new app shell is downloaded.
8. Confirm that your previous scores are still there. Keep your JSON backup.

SCHEDULE
- Day 1: 7 December 2026
- Day 100: 16 March 2027
- 36 consecutive 30-minute sessions per day
- First session: 06:00–06:30
- Last session: 23:30–00:00
