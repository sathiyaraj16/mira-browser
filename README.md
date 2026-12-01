# MIRA Browser — Standalone V1

A privacy-first, standalone Manifest V3 browser extension for **Google Chrome** and **Microsoft Edge** (Chromium).

> **Distribution Note:** GitHub Releases is an alternative manual distribution channel for testing and sideloading, not a replacement for Chrome Web Store or Microsoft Edge Add-ons publishing.

## Features
- **Strict Website Allowlist (11 Services / 16 Exact HTTPS Hosts):**
  - YouTube (`youtube.com`, `www.youtube.com`)
  - YouTube Music (`music.youtube.com`)
  - Google Docs (`docs.google.com`)
  - Google Sheets (`sheets.google.com`)
  - Gmail (`mail.google.com`)
  - Google Calendar (`calendar.google.com`)
  - Google Tasks (`tasks.google.com`)
  - GitHub (`github.com`)
  - Pinterest (`pinterest.com`, `www.pinterest.com`, `in.pinterest.com`)
  - Instagram (`instagram.com`, `www.instagram.com`)
  - Facebook (`facebook.com`, `www.facebook.com`)
- **Per-Site Controls & Optional Host Permissions:** Enable/disable individual sites and grant or revoke host access per site on demand.
- **User-Confirmed Page Reading & Search:** Reads visible page text or searches within supported pages only after explicit user confirmation.
- **Visible-Tab Screenshots:** Captures PNG screenshots strictly via the browser's `captureVisibleTab` API.
- **Dedicated YouTube Music Flow:** Searches `music.youtube.com` only (never falls back to regular YouTube), ranks matching tracks, and requires explicit user selection and confirmation before opening a track.
- **Standalone V1 Architecture:** Operates completely locally with zero external servers, zero browsing history collection, and zero cookie/password/token extraction.

## Manual Installation (From Release ZIP)

1. Download `mira-browser-v1.0.0.zip` from the release assets.
2. Extract the ZIP to a permanent local folder (for example `C:\Extensions\mira-browser-v1.0.0\`). Ensure `manifest.json` is directly inside that folder.

### Google Chrome
1. Open `chrome://extensions/`.
2. Enable **Developer mode** (top-right toggle).
3. Click **Load unpacked**.
4. Select the extracted folder containing `manifest.json`.
5. Pin **MIRA Browser** from the Extensions toolbar menu.

### Microsoft Edge
1. Open `edge://extensions/`.
2. Enable **Developer mode** (left sidebar toggle).
3. Click **Load unpacked**.
4. Select the extracted folder containing `manifest.json`.
5. Pin **MIRA Browser** from the Extensions toolbar menu.

## Installation Troubleshooting
- **`Manifest file is missing or unreadable`:** You selected the parent folder or the `.zip` file directly. Extract the ZIP first and select the folder that directly contains `manifest.json`.
- **Extension disappears after restarting Chrome/Edge:** Do not delete or move the extracted folder after loading it unpacked.
- **`Host permission for <Site> has not been granted yet`:** Open the **Allowlist** tab (or **Current Tab** card) and click **Grant Access** for that website.
- **`Browser internal or restricted pages cannot be read`:** Pages like `chrome://`, `edge://`, `about:`, and Web Store pages are restricted by browser security policy. Switch to an approved HTTPS website.
- **YouTube Music returns no tracks:** Confirm `music.youtube.com` host permission is granted and allow a few seconds for the search tab to finish rendering.

## Privacy Policy
[https://sathiyaraj16.github.io/mira-browser-privacy/](https://sathiyaraj16.github.io/mira-browser-privacy/)
