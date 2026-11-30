# AIRBANPLUS Manager — GitHub Pages PWA package

This package contains the current AIRBANPLUS Manager Stage 1.3.37 HTML prototype, prepared for GitHub Pages hosting and PWA installation.

## Publish
1. Create a **public** GitHub repository named `airbanplus-manager`.
2. Upload all files and folders in this package to the repository root (not the ZIP file itself).
3. In GitHub, open **Settings → Pages**.
4. Choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish. Open the provided HTTPS address.

## Install
- Android: open the HTTPS site in Chrome, then use the browser menu → Install app (or Add to Home screen).
- PC: open the site in Chrome or Edge and use the Install option in the address bar/menu.

## Important limitations
- This PWA caches the application shell for reopening while offline after the first successful online visit. It does not provide background data synchronization.
- The app currently saves business data locally in the browser on each device. Publishing it does not add cloud accounts, secure worker authentication, or two-way sync.
- Data saved while opening the old standalone HTML file is not automatically moved into the hosted website because browser storage is separated by origin. Export/backup existing records before switching.
- The icon files in this starter package are temporary brand-colour icons. Replace them with the approved AIRBANPLUS logo artwork before public release.
- Test all workflows and restore a backup before relying on this hosted version for live business records.


## Catalog PDF import (Stage 1.3.38)
The Catalog includes a PDF intake workflow. It renders one page as one design, extracts selectable PDF text to suggest a design name and Ghana cedi price, and allows review/edit/selection before importing. The first PDF import requires internet access to load the PDF.js engine; the service worker caches the engine for later use on that device. Image-only/scanned PDF pages are rendered but require manual name/price entry (OCR is not included).


## Device notifications (Stage 1.3.39)
The app requests notification permission and displays due/overdue reminders through the service worker notification API. The service worker includes Web Push and notification-click handlers, ready for a push provider. **Closed-app/background push is not active yet:** GitHub Pages is static hosting and cannot schedule or send push messages. A push backend (for example Firebase Cloud Messaging plus server-side scheduling and shared business data) must be configured and tested before claiming background notifications.
