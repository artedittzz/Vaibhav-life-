# Board Mission 2027 — GSEB Class 12 Commerce

A lightweight installable Progressive Web App (PWA) for your personal board preparation.

## Included
- Seven subjects: Accounts, Statistics, Economics, English, Hindi, SPCC and BA
- Subject progress sliders
- Add and tick off textbook chapters
- Daily timetable and weekly subject rotation
- Daily task checklist, hours, notes and test-score log
- 90-day roadmap
- Local backup export/import
- Offline caching after the first successful load

## Important
This is a study planner, not an official GSEB syllabus source. Chapter lists and progress percentages start empty/zero. Add chapter names from your own current textbooks. The 8 Dec 2026–7 Mar 2027 roadmap is provisional; confirm the official board timetable and adjust the plan when published.

## Install on Android home screen
A PWA must be served from an HTTPS website (or localhost) for installation and offline features. Opening `index.html` directly from Downloads is not enough.

### Simple free route: GitHub Pages
1. On a computer or phone browser, sign in to GitHub and create a new **public** repository, e.g. `board-mission-2027`.
2. Upload all four app files: `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`.
3. In the repository, open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish the HTTPS site. Open the published URL in Chrome on your Android phone.
6. In Chrome, tap **⋮ → Install app** or **Add to Home screen** and confirm.
7. Launch it from the new home-screen icon.

You can also host the same files on another HTTPS static host. Do not share your personal progress backup publicly.

## Data and privacy
Progress is stored in browser local storage on the device. It is not automatically synced to ChatGPT or another phone. Use **90-day plan → Export backup** regularly. Import that JSON backup to restore progress on the same or another device.
