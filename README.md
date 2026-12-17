# LAUNCH — Exam Countdown

A personal exam countdown styled like a rocket launch control room. Plain HTML, CSS and JavaScript: no backend, no build step, no dependencies.

## Features

- Name your exam and pick its date and start time (entered in **IST**); edit or reset any time
- Live countdown in **months, days, hours, minutes or seconds** (updates every second)
- Months use real calendar months, plus the remaining days and time
- Live IST clock and date; animated space background
- Saved in `localStorage`; the countdown is always calculated from the current system time, so it stays accurate after the browser is closed or the device is off
- Shows **EXAM TIME REACHED** at zero, rejects invalid or past dates
- Responsive for desktop, tablet and mobile

## Install as an app (PWA)

Once the site is served over HTTPS (GitHub Pages and Vercel both do this), the browser offers to install it:

- **Chrome / Edge / Android:** an in-app "Install LAUNCH" popup appears with an **Install** button. The browser's own install icon in the address bar also works.
- **iPhone / iPad (Safari):** tap Share, then **Add to Home Screen** (the popup explains this).
- Dismissing the popup hides it for 7 days. It never shows once the app is installed.
- Installed, LAUNCH opens in its own window and works offline.
- The install offer does not appear when opening `index.html` straight from disk (`file://`), because browsers require HTTPS or `localhost`.

## Project structure

```
launch-exam-countdown/
├── index.html        # the whole app: HTML + CSS + JavaScript in one file
├── manifest.json     # app name, icons, colours
├── sw.js             # service worker (offline + install)
├── icons/            # app icons
└── README.md
```

## Run locally

Open `index.html` in Chrome or Edge, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy to GitHub Pages

1. Create a new repository on GitHub (for example `launch-exam-countdown`).
2. Upload the contents of this folder so `index.html` is at the repository root, or push from the command line:
   ```bash
   git init
   git add .
   git commit -m "LAUNCH exam countdown"
   git branch -M main
   git remote add origin https://github.com/<your-username>/launch-exam-countdown.git
   git push -u origin main
   ```
3. On GitHub, open **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose **main** and **/ (root)**, then **Save**.
5. After a minute the site is live at `https://<your-username>.github.io/launch-exam-countdown/`.

To update it later, commit and push your changes; Pages redeploys automatically.

## Deploy to Vercel

Import the repository at vercel.com/new. Choose **Other** as the framework, leave the build command empty and the output directory as the root, then deploy. No config file is needed.

## Why one file?

`index.html` contains all of the styling and logic, so it can never lose its stylesheet or scripts when files are moved, uploaded individually or previewed on their own. `manifest.json`, `sw.js` and `icons/` only add install and offline support; the app looks and works the same without them.

## Notes

- After you change files, bump `CACHE = "launch-v1"` in `sw.js` (for example to `launch-v2`) so installed copies refresh.

- Your exam date is stored in this browser on this device. Opening the site on another device, or clearing site data, means setting it again.
- Exam times are entered and shown in India Standard Time (IST, UTC+5:30), and stored as an absolute timestamp.
- Typography uses the Sora font from Google Fonts, with system fallbacks; it is cached for offline use after the first visit.
- Reset deletes the saved date and starts fresh.
