# Lucid website

A static, multi-page website for Lucid, the ad-free YouTube Music client for Android.
No build step and no dependencies.

## Files

- `index.html` : all four pages (Home, Features, Download, About), switched by the URL hash
- `css/style.css` : styles, light and dark themes, reduced-motion and reduced-transparency support
- `js/main.js` : interactive player demo, ASCII background, download popup, mobile menu, page routing
- `assets/favicon.svg` : the Lucid logo

## Run it

Open `index.html` in a browser, or serve the folder with any static host
(GitHub Pages, Netlify, Cloudflare Pages) or locally:

    python3 -m http.server 8000

## New versions

When the site is hosted normally (GitHub Pages, Netlify and so on), it asks GitHub for the newest
release (`/repos/mahie-cs/Lucid/releases/latest`) and rebuilds every download link, file size and
version label from that release's real files. Publishing a new release on GitHub is enough.
The answer is cached in the browser for 10 minutes to stay within GitHub's anonymous rate limit.
If an architecture's file is missing from the newest release, its row is hidden.

If the lookup is blocked or fails, the site falls back to the `VERSION` constant in `js/main.js`
(and to the links written in `index.html`). Keep those current as a safety net.
Links follow `https://github.com/mahie-cs/Lucid/releases/download/v<version>/lucid-<version>-<architecture>.apk`
with the architectures `arm64-v8a`, `armeabi-v7a`, `universal` and `x86_64`.

## Desktop

The desktop version is marked "Upcoming". When it ships, replace the Desktop card on the Download page.
