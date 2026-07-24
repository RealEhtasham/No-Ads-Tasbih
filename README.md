# NO Ads Tasbih

A free, ad-free digital tasbih (dhikr) counter for Android. Read your own Arabic text or a photo while you count, get reminders, and track your daily streaks — no login, no ads, no distractions.

## Features

- **Tap-to-count** with a bead-ring progress visual, gentle vibration, and a beep when you reach your target
- **Custom target number** (33, 99, 100, 1000, or any number you choose)
- **Your own reading material** — paste any Arabic text, or upload a photo to read from
- **Photo cropping** — crop the photo right after selecting it, before saving
- **Adjustable text size** — A− / A+ controls on the reading panel, saved for next time
- **Saved dhikr library** — save named texts/photos once, tap to reload instantly (no re-pasting or re-uploading)
- **Reminders** — set daily times with labels; sends a notification when it's dhikr time
- **History & streaks** — current streak, best streak, today/week/all-time totals, daily average, and a 7-day activity chart
- **Undo & reset** for the current count
- **Everything saves automatically** — closing and reopening the app keeps your count, target, reading material, and stats

## Tech

A single-page installable web app (PWA):
- Plain HTML/CSS/JavaScript, no build step or frameworks
- `manifest.json` + `sw.js` (service worker) for offline support and installability
- Notifications API for reminders
- No backend, no accounts, no analytics — everything is stored locally on your device

## Files

| File | Purpose |
|---|---|
| `index.html` | The entire app (UI + logic) |
| `manifest.json` | App name, icons, and PWA install config |
| `sw.js` | Service worker — offline caching + notification handling |
| `icon-192.png`, `icon-512.png` | App icons |
| `icon-maskable-512.png` | Adaptive icon for Android |

## Install it

**Quickest way (no app store):**
1. Open your GitHub Pages link for this repo in Chrome on Android
2. Tap ⋮ menu → **Add to Home screen**

**As a real installable `.apk`:**
1. Host this repo with GitHub Pages (Settings → Pages → deploy from `main`)
2. Go to [pwabuilder.com](https://www.pwabuilder.com), paste your Pages URL
3. Package for stores → Android → download the generated `.apk`
4. Install it on your phone (allow installs from this source when prompted)

## Privacy

No login, no account, no ads, no third-party tracking. Your dhikr text, photos, counts, and stats stay on your device (or in your browser's local app storage) — nothing is sent to a server.

## License

Personal project — use and modify freely for your own purposes.
