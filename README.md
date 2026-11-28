# ETool — Edit Tool

Mobile-first, static PWA intended for GitHub Pages. Monochrome pencil icon, local archive via IndexedDB, browser image resize/export, local video frame extraction, edit idea generator and trend-search shortcuts.

## Publish to GitHub Pages
1. Create a GitHub repository (e.g. `etool`).
2. Upload all files in this folder to the repository root.
3. Settings → Pages → deploy from branch → `main` → `/ (root)`.
4. Open the Pages URL on mobile. In browser menu, Add to Home Screen/Install.

## Archive
Storage uses IndexedDB in the browser. Files are stored locally on that device/browser. Clear site data or uninstalling may erase them. Export/download archived files before clearing storage.

## Download limitations
GitHub Pages is static and cannot run yt-dlp or a server-side extractor. URL fetching in this app works only with direct media URLs and servers that allow browser CORS. Platform video extraction (TikTok/Instagram/YouTube etc.) requires a backend or provider API, and is not implemented in this GitHub-only build. Imported downloaded files can be archived and re-downloaded inside the app.

## Update
Edit the files and push to GitHub. For cache changes, increment `CACHE` in `sw.js` (e.g. `etool-shell-v2`) and update the What's New section in `index.html`.
