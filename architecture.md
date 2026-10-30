# Architecture

The site is static: GitHub Pages serves files from the `main` branch exactly as they are. There is no server code, database or build step.

## Files

```
index.html                  The whole page: content, SEO tags and structured data
404.html                    Not-found page
favicon.ico, favicon.svg    Browser icons
site.webmanifest            App name and icons for "Add to Home Screen"
rachit-ratnam-mudaliar.vcf  Contact card behind "Save contact"
sitemap.xml, robots.txt     For search engines
.nojekyll                   Tells GitHub Pages to serve files as-is
assets/css/site.css         All styles
assets/js/theme.js          Applies the saved theme before the page paints
assets/js/site.js           All behaviour
assets/img/                 Photo, share card, icons, QR code
assets/fonts/               Self-hosted fonts and their licence
```

## Page structure

The page is one `<main>` with five numbered **sheets**, like a set of engineering drawings:

| Sheet | Section id | Content |
|---|---|---|
| 01 Profile | `#profile` | Name, statement, photo with dimension lines, title block |
| — | — | Numbers strip (4 facts) |
| 02 Journey | `#journey` | Map and six chapters |
| 03 Education | `#education` | Current degree, courses, earlier schooling, skills |
| 04 Beyond the screen | `#beyond` | Faith, discipline, community, starting over |
| 05 Contact | `#contact` | Email, contact card, profile links, QR code |

## JavaScript (`assets/js/site.js`)

Each feature is independent. If one fails, the rest still work, and the page is fully readable with JavaScript turned off.

| Feature | What it does |
|---|---|
| Clickjacking guard | If another site loads the page in a frame, it breaks out to the real page |
| Theme switch | Cycles Auto → Light → Dark and remembers the choice in `localStorage` |
| Copy email | Copies the address with the Clipboard API and announces it to screen readers |
| Clock | Shows Kaunas local time in the footer |
| Section highlight | Marks the nav link for the section in view |
| Inspect mode | See [[Inspect Mode]] |

`theme.js` is loaded separately in `<head>` so the saved theme is applied before the first paint, avoiding a flash of the wrong colours.

## Weight

About 250 KB on first visit, in 11 requests, almost all of it fonts and the photo. Repeat visits load from the browser cache.