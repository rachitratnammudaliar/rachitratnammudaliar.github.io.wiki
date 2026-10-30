# Accessibility and Testing

## Built in

- Semantic structure: one `<h1>`, sections labelled by their headings, ordered lists for sequences, a real `<table>` for schools
- A "Skip to content" link for keyboard users
- Visible focus outlines, thicker on TVs for remote-control navigation
- Every image has alt text; both maps have SVG titles
- All tap targets are at least 44 × 44 px
- Colour contrast meets WCAG AA in light and dark themes
- Copy-email results are announced to screen readers
- Reduced-motion preference is respected

## Last test: 30 October 2026

Tested in Chromium at 10 sizes: 240×300 (watch), 320×568, 360×740, 390×844, 768×1024, 1024×768, 1440×900, 1920×1080, 2560×1440 and 3840×2160.

| Check | Result |
|---|---|
| Horizontal scrolling | None at any size |
| Console and security-policy errors | 0 |
| Tap targets under 44 px | 0 |
| Headings | One `<h1>`, correct order |
| Images without alt text | 0 |
| Structured data | Valid: Person, WebSite, ProfilePage |
| Internal links and files | No broken anchors or missing files |
| Colour contrast | Ink 15:1, graphite 6:1+, accent 6.9:1+ |

## How to re-test

1. **Lighthouse:** Chrome DevTools → Lighthouse → Mobile and Desktop
2. **Responsive:** DevTools → device toolbar; try 240px wide for the watch layout
3. **Keyboard:** Tab through the page; every control should be reachable and visibly focused
4. **Console:** no red errors, especially CSP violations
5. **Rich Results Test** for the structured data