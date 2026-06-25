# Cabinet Estimator – Web App

Mobile-friendly Progressive Web App for Sego Woodworking cabinet and countertop estimates.

## Features

- Open and edit `.estimator` JSON files from your device
- Add/rename/delete rooms and line items
- Product dropdown auto-filled from `products.json`
- Markup percentage selector (0–30%)
- Estimate summary with room subtotals, markup, and project total
- Save estimates back to device as `.estimator` files
- Export customer quotes as PDF (description + qty only, no prices shown)
- Works offline via service worker

## Local use (no server needed)

Just open `index.html` directly in Chrome or Edge on your desktop:

```
C:\DEV\estimatortool\web-app\index.html
```

> Note: The file open/save features use the browser File API and work without a server.
> The service worker and "Add to Home Screen" features require HTTPS (GitHub Pages).

---

## Deploy to GitHub Pages (free hosting)

### Step 1 – Create a GitHub repository

1. Go to [github.com](https://github.com) and sign in
2. Click **New repository**
3. Name it something like `cabinet-estimator`
4. Set it to **Public**
5. Click **Create repository**

### Step 2 – Push the web-app folder

In PowerShell or Command Prompt, from inside `C:\DEV\estimatortool\web-app\`:

```powershell
git remote add origin https://github.com/ethanrobertbeckner-lab/estimator-tool-for-brad-1.1.git
git branch -M main
git push -u origin main
```

Replace `YOUR_USERNAME` with your GitHub username.

### Step 3 – Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** → **Pages** (left sidebar)
3. Under **Source**, select **Deploy from a branch**
4. Choose branch: `main`, folder: `/ (root)`
5. Click **Save**

After about 60 seconds, your app will be live at:

```
https://YOUR_USERNAME.github.io/cabinet-estimator/
```

### Step 4 – Add to Home Screen (mobile)

**iPhone (Safari):**
1. Open the URL in Safari
2. Tap the Share button (box with arrow)
3. Tap **Add to Home Screen**
4. Tap **Add**

**Android (Chrome):**
1. Open the URL in Chrome
2. Tap the three-dot menu
3. Tap **Add to Home screen**
4. Tap **Add**

The app installs like a native app with offline support.

---

## Updating the app

After making changes to any files:

```powershell
git add -A
git commit -m "Update estimator"
git push
```

GitHub Pages will automatically redeploy within ~60 seconds.

## File structure

```
web-app/
  index.html      # Full app (HTML + CSS + JS, single file)
  products.json   # Product catalog
  manifest.json   # PWA manifest (name, icons, theme)
  sw.js           # Service worker for offline support
  README.md       # This file
```
