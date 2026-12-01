# Changelog — MIRA Browser

## [1.0.0] — 2026-12-01 (Standalone V1)

### Added
- **Manifest V3 Extension Core:** Shared codebase for Google Chrome (114+) and Microsoft Edge with strict CSP (`script-src 'self'; object-src 'none';`), minimal permissions (`activeTab`, `storage`, `scripting`), and 16 exact `optional_host_permissions`.
- **Strict Hostname Allowlist & Redirect Guard:** Exact `Map`/`Set` validation across 11 services (16 HTTPS hostnames, including `in.pinterest.com`), blocking non-HTTPS schemes, embedded credentials, explicit ports, and unsafe external redirect parameters.
- **MIRA-Themed Popup UI:** 4-tab segmented interface (**Overview**, **Allowlist**, **Music**, **Privacy**) using MIRA Chat design tokens, light/dark `prefers-color-scheme` support, Lucide icons, and the official MIRA icon (`assets/icon.png`).
- **YouTube Music Dedicated Search & Ranking:** Background-tab search strictly on `music.youtube.com` (never falling back to `youtube.com`), SPA retry scanning, relevance ranking, and user confirmation before track playback.
- **Page Actions & Privacy Controls:** User-confirmed visible text extraction, in-page search on supported sites, `captureVisibleTab` PNG screenshots, local-only `chrome.storage.local` preferences, and **Reset Local Settings**.
- **Standalone V1 Bridge Interface:** Clean `MiraBridgeAdapter` stub for future MIRA Desktop integration.
- **Automated Test Suite:** 9 Vitest test files (44 tests) covering allowlisting, URL/redirect security, permissions, content scripts, YouTube Music relevance/flow, Pinterest access, popup UI, and Chrome/Edge manifest compatibility.
