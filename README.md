# GOC 2026 PWA — GitHub Pages Setup Guide

## Step 1 — Add your Apps Script URL
Open `index.html` and find line:
```
src="APPS_SCRIPT_URL"
```
Replace `APPS_SCRIPT_URL` with your actual deployment URL, e.g.:
```
src="https://script.google.com/macros/s/AKfycb.../exec"
```

## Step 2 — Create a GitHub repository
1. Go to https://github.com/new
2. Repository name: `goc2026` (or anything you like)
3. Set to **Public**
4. Click **Create repository**

## Step 3 — Upload all files
1. On your new repo page click **"uploading an existing file"**
2. Upload ALL files keeping this exact structure:
```
goc2026/
├── index.html
├── manifest.json
├── sw.js
└── icons/
    ├── icon-72x72.png
    ├── icon-96x96.png
    ├── icon-128x128.png
    ├── icon-144x144.png
    ├── icon-152x152.png
    ├── icon-192x192.png
    ├── icon-384x384.png
    └── icon-512x512.png
```
3. Click **Commit changes**

## Step 4 — Enable GitHub Pages
1. Go to your repo → **Settings** → **Pages** (left sidebar)
2. Under "Branch" select **main** and folder **/ (root)**
3. Click **Save**
4. Wait ~60 seconds, then your app is live at:
   `https://YOUR-GITHUB-USERNAME.github.io/goc2026`

## Step 5 — Install on phones
### Android (Chrome):
- Open the URL in Chrome
- Tap the **"Install GOC 2026"** banner that appears
- OR tap ⋮ menu → "Add to Home screen"

### iPhone (Safari):
- Open the URL in Safari
- Tap the **Share** button (box with arrow)
- Scroll down → tap **"Add to Home Screen"**
- Tap **Add**

The app will appear on the home screen with the GOC 2026 icon
and open fullscreen with no browser bar — just like a native app!
