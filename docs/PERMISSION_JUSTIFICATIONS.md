# Chrome Web Store Permission Justifications — MIRA Browser

## Required Permissions
| Permission | Justification |
|---|---|
| `activeTab` | Grants temporary, user-initiated access to the currently active tab's URL, title, and visible-tab screenshot (`chrome.tabs.captureVisibleTab`) only when the user opens the MIRA Browser popup. Prevents background tracking or broad tab access. |
| `storage` | Persists the user's local allowlist enable/disable toggles and privacy preferences in `chrome.storage.local`. Never synced or transmitted externally. |
| `scripting` | Injects the read-only `content-script.js` on demand when the user explicitly clicks **Read Page Content** or **Search** on an approved, enabled website. |

## Optional Host Permissions (`optional_host_permissions`)
MIRA Browser declares **16 exact HTTPS origins** (covering 11 approved web services) as `optional_host_permissions` instead of required host permissions:
- `https://youtube.com/*`, `https://www.youtube.com/*`
- `https://music.youtube.com/*`
- `https://docs.google.com/*`
- `https://sheets.google.com/*`
- `https://mail.google.com/*`
- `https://calendar.google.com/*`
- `https://tasks.google.com/*`
- `https://github.com/*`
- `https://pinterest.com/*`, `https://www.pinterest.com/*`, `https://in.pinterest.com/*`
- `https://instagram.com/*`, `https://www.instagram.com/*`
- `https://facebook.com/*`, `https://www.facebook.com/*`

**Why Optional:** Users grant or revoke access per website on demand. MIRA Browser never requests `<all_urls>`, `cookies`, `history`, or `tabs`.

## Content Security Policy
`script-src 'self'; object-src 'none';` — No remote executable scripts, no `eval`, and no inline script execution.
