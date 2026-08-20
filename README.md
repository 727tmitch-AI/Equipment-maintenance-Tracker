# Service Log — equipment maintenance tracker

Installable web app (PWA) for tracking maintenance intervals on machinery and fleet
vehicles by runtime hours and mileage. Data is stored locally in the browser.

## Publish on GitHub Pages

1. Create a new repository on github.com (Public — Pages needs Public on free accounts).
2. Upload **every file in this folder**, keeping the structure:
   - `index.html`
   - `Maintenance Tracker.dc.html`
   - `support.js`
   - `styles.css`
   - `manifest.webmanifest`
   - `sw.js`
   - `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`
   (Drag and drop works: repo page -> Add file -> Upload files -> commit.)
3. Repo **Settings -> Pages**. Source: *Deploy from a branch*. Branch: `main`, folder: `/ (root)`. Save.
4. Wait ~1 minute, then open `https://<your-username>.github.io/<repo-name>/`.
5. On the phone: open that URL in Chrome (Android) or Safari (iPhone).
   - Android/Chrome: an **Install** banner appears in the app, or menu -> *Install app*.
   - iPhone/Safari: Share -> *Add to Home Screen*.

After installing it runs full-screen and works offline.

## Notes

- Data lives in that browser's local storage: it is per-device, and clearing site data erases it.
  Multi-device or multi-user access needs a backend and login.
- Do **not** publish this repo Private and expect Pages to work on a free plan.
