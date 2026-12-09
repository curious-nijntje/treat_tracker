# Treat Tracker

A small web app to help cut down on sweet treats. Log each treat against a weekly limit (3 by default), mark treat-free days with a star, and see it all on a month calendar.

It's a plain HTML/CSS/JavaScript PWA: no frameworks, no build step, no accounts, no backend. Data stays in your browser's `localStorage` on your own device.

**Live app:** https://curious-nijntje.github.io/treat_tracker/

## Features

- **Home:** shows how many treats you've had this week (for example "You've had 2/3 treats this week"), with buttons to log a treat or a no-treat day for today.
- **Streak:** counts finished weeks in a row where you logged something and stayed within your limit.
- **Calendar:** a Monday-to-Sunday month view with 🧁 for treats and ⭐ for treat-free days. Tap any day, past days included, to set a treat, a star, or clear it.
- **Backup:** export your data as a JSON file and import it again later. Import checks the whole file before it replaces anything.
- **Works offline** and can be added to your phone's home screen.

## How it works

- Weeks run **Monday to Sunday**.
- A day holds either **one star** or **one or more treats**, never both. Picking a star replaces that day's treats, and picking a treat removes the star.
- Nothing is filled in automatically. Empty days stay empty.
- The weekly count is worked out from your entries each time; it is never stored.
- The current week doesn't count toward the streak until it's over, and a week with no entries ends the streak.

## Install on your phone

1. Open the live app link in your phone's browser (Safari on iPhone, Chrome on Android).
2. **iPhone:** tap Share, then **Add to Home Screen**.
   **Android:** tap the ⋮ menu, then **Add to Home screen** or **Install app**.

Your data lives only on that device and in that browser, so export a backup now and then.

## Run it locally

No install needed. Serve the folder with any static web server, for example:

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000. (Opening `index.html` directly as a file mostly works, but the offline service worker needs a server.)

## Tests

The weekly count, streak and backup logic have tests that run with Node, no extra packages:

```sh
node weekly.test.js
node storage.test.js
```

## Project files

| File | What it does |
| --- | --- |
| `index.html` | Page layout and styles |
| `app.js` | Screens, buttons, calendar, and the weekly limit setting |
| `weekly.js` | Weekly count and streak logic |
| `storage.js` | Loading, saving and backups. The only file that touches `localStorage` |
| `sw.js` | Service worker for offline use |
| `manifest.webmanifest`, `icons/` | Lets the app install to a home screen |
| `*.test.js` | Tests |

## Changing the weekly limit

Edit `WEEKLY_LIMIT` at the top of `app.js`.

## Roadmap

- **Phase 2:** a phone home-screen widget. A PWA can't provide one, so this needs a small backend or a native wrapper. All data access is kept in `storage.js` to make that swap easier.
- A week strip of stars and cupcakes at the top of the calendar.
