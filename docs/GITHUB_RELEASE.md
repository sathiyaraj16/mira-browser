# GitHub Release Draft — MIRA Browser v1.0.0 (Standalone V1)

- **Target Repository:** `https://github.com/sathiyaraj16/mira-browser`
- **Tag:** `browser-v1.0.0`
- **Title:** `MIRA Browser v1.0.0 (Standalone V1)`
- **Release Asset:** `W:\chat_bot\browser-extension\release\mira-browser-v1.0.0.zip` (`118,561` bytes)

> **Note:** GitHub Releases is an alternative manual distribution channel for sideloading and testing, not a replacement for Chrome Web Store or Microsoft Edge Add-ons publishing.

---

## Release Description

**MIRA Browser v1.0.0 (Standalone V1)** is a privacy-first, standalone Manifest V3 extension for **Google Chrome** and **Microsoft Edge**.

### Highlights
- **Strict 11-Service / 16-Host Allowlist:** Supports YouTube, YouTube Music, Google Docs, Google Sheets, Gmail, Google Calendar, Google Tasks, GitHub, Pinterest (`pinterest.com`, `www.pinterest.com`, `in.pinterest.com`), Instagram, and Facebook.
- **Optional Per-Site Permissions:** Grant or revoke browser host permissions per website on demand—no `<all_urls>`, no browsing history collection, and no cookie/password/token extraction.
- **User-Confirmed Page Actions:** Read visible page text, search supported pages, and capture visible-tab screenshots via `captureVisibleTab`.
- **Dedicated YouTube Music Search:** Routes exclusively to `music.youtube.com` (never regular YouTube), scans and ranks matching tracks, and requires explicit user selection and confirmation before opening a track.
- **Standalone V1:** Runs completely locally inside your browser with zero external telemetry.

### Manual Installation
1. Download `mira-browser-v1.0.0.zip` from the Release Assets below and extract it to a permanent folder.
2. **Chrome:** Open `chrome://extensions/` → enable **Developer mode** → **Load unpacked** → select the extracted folder (containing `manifest.json`).
3. **Edge:** Open `edge://extensions/` → enable **Developer mode** → **Load unpacked** → select the extracted folder (containing `manifest.json`).

### Documentation & Privacy Policy
- **Chrome Installation:** `docs/CHROME_INSTALLATION.md`
- **Edge Installation:** `docs/EDGE_INSTALLATION.md`
- **Privacy Policy:** https://sathiyaraj16.github.io/mira-browser-privacy/
