# Installing MIRA Browser on Microsoft Edge (Chromium)

MIRA Browser uses a single shared Manifest V3 codebase compatible with both Google Chrome and Microsoft Edge.

## Prerequisites
- Microsoft Edge 114 or later (Chromium-based)
- Built extension directory `browser-extension/dist/` (run `npm run build` inside `browser-extension/` if not already built)

## Load Unpacked (Developer / Testing Mode)
1. Open Microsoft Edge and navigate to `edge://extensions/`.
2. Enable **Developer mode** using the toggle in the left sidebar (or bottom-left).
3. Click **Load unpacked**.
4. Select the `W:\chat_bot\browser-extension\dist` folder.
5. Click the **Extensions** icon in the toolbar and pin **MIRA Browser**.

## Verifying Compatibility on Edge
1. Open the **MIRA Browser** popup.
2. Confirm `Overview`, `Allowlist`, `Music`, and `Privacy` tabs render cleanly.
3. Test **Capture Screenshot** on an approved website to verify `chrome.tabs.captureVisibleTab` works identically on Edge.
4. Test **Grant Access** / **Revoke Access** in the **Allowlist** tab to verify `chrome.permissions` optional host permissions.
