# Known Limitations & Pending Work — MIRA Browser Standalone V1

## Known Limitations (V1)
1. **Standalone Mode Only**: The MIRA Desktop bridge (`src/bridge/interface.ts`) is intentionally a V1 stub (`standalone_v1`). It does not connect to MIRA Desktop, local backend servers, or Native Messaging hosts in this release.
2. **Canvas-Rendered Apps (Google Docs / Sheets)**: Google Docs and Google Sheets render portions of their editor inside `<canvas>` or complex virtualized DOM layers. `extractPageContent` and `searchPageContent` read accessible DOM text and headings, so canvas-only text may not be fully captured.
3. **In-Page Search Scope**: `instagram.com` and `facebook.com` have `supportsSearch` disabled in V1 to avoid brittle feed scraping; visible text reading remains available with explicit user permission.
4. **YouTube Music Playback**: Searching opens `https://music.youtube.com/search?q=...` and requires explicit user selection/confirmation before opening a track URL. Automated playback control or ad/subscription bypass is intentionally unsupported.
5. **Automated Browser E2E**: Unit, component, permission, content-script, and manifest compatibility tests run in Vitest + JSDOM with mocked `chrome.*` APIs. Manual verification in live Chrome and Edge is documented in `CHROME_INSTALLATION.md` and `EDGE_INSTALLATION.md`.

## Pending Work for Future Releases
- Implement authenticated MIRA Desktop bridge (`MiraBridgeAdapter` via Native Messaging or local loopback with user pairing).
- Add optional localized UI strings (`_locales/`) for multi-language Chrome Web Store distribution.
- Add Playwright/Puppeteer live Chromium E2E test harness against unpacked `dist/`.
