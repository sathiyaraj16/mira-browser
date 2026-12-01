# Privacy Policy — MIRA Browser (Standalone V1)

**Effective Date:** November 30, 2026  
**Extension Name:** MIRA Browser  
**Version:** 1.0.0 (Standalone V1)

## 1. Overview
MIRA Browser is a standalone browser extension designed with a strict privacy-first architecture. It operates entirely locally inside your browser and does not communicate with external servers or cloud backends.

## 2. Data We Do NOT Collect
MIRA Browser **never** collects, reads, stores, or transmits:
- Browsing history
- Cookies, session identifiers, passwords, or authentication tokens
- Keystrokes, form inputs, or personal account credentials
- Analytics, telemetry, or crash reports

## 3. Local Storage
MIRA Browser uses `chrome.storage.local` solely on your device to store:
- Your per-site allowlist enable/disable preferences
- Your privacy control toggles (such as read confirmation, playback confirmation, redirect blocking, and screenshot toggle)

You can clear all locally stored preferences at any time from the **Privacy** tab using **Reset Local Settings**.

## 4. Website Access & Permissions
- MIRA Browser restricts all features to a strict, hardcoded allowlist of 11 approved web services (16 exact HTTPS hostnames).
- Host permissions are requested **optionally** and **only** when you explicitly click **Grant Access** for a specific approved website.
- Page reading and in-page search run only when initiated by you in the popup and only on approved, enabled tabs.
- Screenshots use the browser's built-in `captureVisibleTab` API and remain strictly in your local popup session unless you choose to save the PNG file.

## 5. Third-Party Sharing
MIRA Browser does not sell, rent, or transmit any user data to third parties.

## 6. Contact
For privacy questions or support, please refer to the project repository documentation.
