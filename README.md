# Daymark 2.0
Dark premium, responsive weekly planner and habit tracker.

## Included
- Daily planner with task priority and completion
- Weekly habits, goals, stats and completion chart
- Week history and reflection
- Local browser storage
- PIN lock (basic local app lock)
- JSON export/import for Google Drive backup and restore
- PWA manifest and service worker for offline caching when hosted over HTTPS

## Privacy and Google Drive
Set the Drive folder to **Restricted** and share only with chosen Google accounts. Export a Daymark JSON backup and upload it there. On another device, download that backup and use Import backup.

Drive backup is manual, not automatic cross-device sync. PIN is a local convenience lock, not strong encryption. Keep your Drive account secure and don't share backup files publicly.

## Host on GitHub Pages
Upload `index.html`, `manifest.json`, and `sw.js` to the repository root. Enable Pages on `main` / root. Open the Pages URL and use browser menu → Install app / Add to Home Screen.
