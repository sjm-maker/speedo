# Pace — Offline Movement Speedometer

## 1. Host on GitHub Pages
1. Create a GitHub repository and upload all files in this folder (`index.html`, `manifest.json`, `sw.js`, `icon.svg`).
2. Go to **Settings -> Pages**, choose the `main` branch (`/` root), and save.
3. Open your `https://<username>.github.io/<repo>/` URL once while online so the Service Worker caches the app and Google Fonts for 100% offline use.

## 2. Package for Google Play Store
1. Once live on GitHub Pages, paste your URL into **PWABuilder** (`https://www.pwabuilder.com`).
2. Add a 512x512 PNG icon in `manifest.json` if Play Console requires a raster icon alongside `icon.svg`.
3. Download the Android `.aab` (Trusted Web Activity) package and upload it to Google Play Console.
