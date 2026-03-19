# Sandveld Buy & Sell — Rent-to-Own App

## Files in this folder
- `index.html` — the main app
- `manifest.json` — PWA manifest
- `sw.js` — service worker (offline support)
- `icon-192.png` — app icon
- `icon-512.png` — app icon (large)

---

## How to host on GitHub Pages (free)

### Step 1 — Create a GitHub account
1. Go to https://github.com and sign up (free)

### Step 2 — Create a new repository
1. Click the **+** button top right → **New repository**
2. Name it: `sandveld-contracts`
3. Set it to **Public**
4. Click **Create repository**

### Step 3 — Upload the files
1. Click **uploading an existing file**
2. Drag ALL 5 files into the upload area:
   - index.html
   - manifest.json
   - sw.js
   - icon-192.png
   - icon-512.png
3. Click **Commit changes**

### Step 4 — Enable GitHub Pages
1. Go to **Settings** tab in your repository
2. Scroll down to **Pages** in the left menu
3. Under **Source**, select **Deploy from a branch**
4. Set branch to **main**, folder to **/ (root)**
5. Click **Save**
6. Wait 2 minutes — your app will be live at:
   `https://YOUR-USERNAME.github.io/sandveld-contracts`

### Step 5 — Install on your Samsung S20 FE
1. Open Chrome on your phone
2. Go to your GitHub Pages URL
3. A banner will appear: **"Install Sandveld App"** → tap **Install**
4. The app installs to your home screen like a real app!

---

## Important
- Your contracts are stored on your phone (localStorage)
- Always use the Backup tab to export your data regularly
- The app works fully offline once installed
