GOD REPORT — UPDATED APP

FILES
- index.html: updated app and 100-day tracking table
- manifest.webmanifest: Android/PWA install information
- service-worker.js: offline app shell and app update handling
- icon-192.png and icon-512.png: app icons

IMPORTANT: KEEP THE SAME GITHUB PAGES ADDRESS
The updated app keeps the original LocalStorage key:
  god-report-data-v1

To keep your existing entries, update the files in the SAME GitHub repository
and keep the SAME GitHub Pages URL/origin. Do not create a new repository/site
for this update. The app does not clear the old LocalStorage data.

DATA STORAGE
- Scores save to this browser/device as you type.
- A second local recovery copy is maintained automatically.
- Export JSON creates a separate backup file.
- Restore JSON merges backup scores into the current report; days/scores not
  present in the backup are kept. Matching scores use the backup value.
- Data is browser/device-local. It does not automatically sync between devices
  or browsers. Keep JSON backups in a separate safe location.
- Clearing browser/site data can still remove browser-local records.

PUBLISH THE UPDATE
1. Open the SAME GitHub repository used for the current God Report website.
2. Open the repository's file list.
3. Upload these six files from this folder and choose to replace the existing
   files: index.html, manifest.webmanifest, service-worker.js, icon-192.png,
   icon-512.png, README.txt.
4. Commit the changes.
5. Open the SAME published GitHub Pages URL. Refresh the page after deployment.
6. On Android, reopen the installed app while online once so the updated app
   shell can download. The browser's local records stay on that same origin.

SCHEDULE
- Day 1: 7 December 2026
- Day 100: 16 March 2027
- 36 consecutive 30-minute sessions per day
- From 06:00–06:30 through 23:30–00:00
