# Installing MIRA Browser on Google Chrome

## Prerequisites
- Google Chrome 114 or later (Windows, macOS, or Linux)
- Built extension directory `browser-extension/dist/` (run `npm run build` inside `browser-extension/` if not already built)

## Load Unpacked (Developer / Testing Mode)
1. Open Google Chrome and navigate to `chrome://extensions/`.
2. Enable **Developer mode** using the toggle in the top-right corner.
3. Click **Load unpacked**.
4. Select the `W:\chat_bot\browser-extension\dist` folder.
5. Pin **MIRA Browser** from the Extensions toolbar puzzle icon for quick access.

## Verifying Installation
1. Click the **MIRA Browser** icon in the toolbar.
2. Confirm the header shows **Standalone V1**.
3. Navigate to an approved website (for example `https://github.com` or `https://music.youtube.com`) and verify the Current Tab card shows **Approved**.
4. Navigate to an unapproved website (for example `https://example.com`) and verify it shows **Blocked / Unapproved**.
5. Click **Grant Page Access** on an approved tab to test optional host permission prompts.
