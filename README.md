# Date-pon

A paper capsule machine for couples. Pick your neighborhood, fill in tonight's order form, turn the crank three times to get an **eat**, a **do** and a **sweet** sticker, stamp a night, then send the plan as a postcard image or an invite link your partner can stamp.

Everything runs in the browser. There is no build step, server or database.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app: markup, styles and script |
| `manifest.webmanifest` | Lets phones install it to the home screen |
| `sw.js` | Offline support (caches the app, icons and fonts) |
| `icons/` | App icons (`icon.svg` is the source for the PNGs) |

## Deploy

It's a static site, so point any host at the repository root with **no build command** and **output directory `/`** (or `.`):

- **Cloudflare Pages:** Workers & Pages → Create → Pages → Connect to Git → pick this repo. Framework preset: None.
- **Vercel:** Add New → Project → import this repo. Framework preset: Other.
- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / root.

Every push to `main` redeploys.

## Install on a phone

Open the deployed address in Safari (iPhone) or Chrome (Android), then **Share → Add to Home Screen** (iPhone) or **Install app** (Android).

## Notes

- Sharing the postcard uses the phone's share sheet when it's available, and falls back to downloading the image.
- Invite links carry the whole plan in the `#date-…` part of the address, so they work without a server. A partner's "I'm in" stamp is saved on their own device.
- Your place, preferences and used stickers are remembered in the browser's local storage.
- When you change `index.html` or the icons, bump `VERSION` in `sw.js` so installed copies pick up the update.
- Date ideas describe kinds of places rather than naming real venues.
