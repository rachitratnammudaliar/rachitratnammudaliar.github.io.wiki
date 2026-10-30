# Security

GitHub Pages serves the site over HTTPS but doesn't let sites set their own HTTP headers. Everything below is done from inside the page.

## Content-Security-Policy

Set with a `<meta http-equiv="Content-Security-Policy">` tag:

```
default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self';
font-src 'self'; connect-src 'self'; manifest-src 'self'; base-uri 'none';
form-action 'none'; object-src 'none'; upgrade-insecure-requests
```

What it means:

- **Only files from this site can load.** A script, style, image or font from anywhere else is blocked.
- **No inline scripts or styles.** All code lives in `.js` and `.css` files, so injected code can't run.
- **No forms, plugins or base-URL tricks.**

If you add something from another site, it will be blocked until you add that host to the policy. Check the browser console after changes.

## Clickjacking

The `frame-ancestors` rule and `X-Frame-Options` header only work as HTTP headers, which GitHub Pages can't send. Instead, `site.js` checks whether the page is inside a frame and breaks out to the real page.

## Privacy

- No analytics, trackers or cookies.
- No third-party requests: fonts and images are self-hosted.
- The theme choice is stored in the visitor's own browser only.
- Links to other sites use `rel="noopener"`, and the referrer policy is `strict-origin-when-cross-origin`.
- The page deliberately shows no phone number, home address or date of birth.

## Repository settings to keep on

- **Settings → Pages → Enforce HTTPS**
- **Settings → Code security → Dependabot alerts** (harmless with no dependencies, useful later)