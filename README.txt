LOOTBOX — deployment bundle

Files:
- index.html: the full website
- manifest.webmanifest: installable web app metadata
- sw.js: offline shell and static asset cache
- icon.svg, icon-192.png, icon-512.png: app icons

Deploy:
1. Extract this ZIP.
2. Upload ALL files and folders to the root of your GitHub repository.
3. In GitHub, open Settings > Pages.
4. Select Deploy from a branch, choose main and /(root), then Save.
5. Open the published HTTPS URL once while online. The service worker will cache the app shell and same-origin assets for later offline visits.

Notes:
- Favorites, recent tools, theme, notes and checklists use local browser storage on that device/browser.
- Some tools use external libraries from CDNs (such as PDF and QR tools). They may require an internet connection until the library has been cached.
- Direct media URL downloads depend on the source server allowing browser access (CORS). This does not bypass platform protections.
- The AI section builds prompts locally; it is not connected to an AI API.
