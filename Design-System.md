# Design System

The page is designed as an **engineering drawing of a person**. Every visual device comes from technical drawing, so the style has a reason rather than being decoration.

## Drawing devices

| Device | Where | Meaning |
|---|---|---|
| Grid paper (24px and 120px) | Page background | Drafting paper |
| Rulers | Top and left edges | Measurement, precision |
| Numbered sheets (01–05) | Each section | A drawing set |
| Crop marks and dimension lines | Photo | The photo is "specified": 480 × 480 px |
| Title block | Under the profile | The information box on every technical drawing |
| Plotted route and Detail A | Journey map | Real coordinates, zoomed detail like a drawing callout |

## Colours

All colours are CSS custom properties at the top of `site.css`.

| Token | Light | Dark | Use |
|---|---|---|---|
| `--paper` | `#eef0ec` | `#121519` | Background |
| `--surface` | `#f7f8f5` | `#1a1e23` | Raised areas |
| `--ink` | `#16191d` | `#e7e9e6` | Text, sheet borders |
| `--graphite` | `#535a62` | `#9aa2a9` | Secondary text |
| `--rule` | `#cdd2ce` | `#2c3238` | Thin dividers |
| `--accent` | `#2442c4` | `#8ea4ff` | Cobalt: links, map route, sheet numbers |

Contrast against the background: ink 15:1, graphite 6:1 or better, accent 6.9:1 or better. All meet WCAG AA.

## Typography

| Role | Typeface | Why |
|---|---|---|
| Headings, labels, buttons | Inter Display (500, 600) | Tight, precise display sans |
| Body text | Lora (variable) | A warm serif that keeps long reading comfortable |
| Data, coordinates, sheet numbers | System monospace | Reads as technical annotation |

Fonts are subset to Latin characters and self-hosted, so no request goes to Google Fonts.

## Motion

One page-load moment only: the name rises in and the photo "develops" from grey to colour. Everything else moves only in response to the visitor. Motion is turned off for anyone who has reduced motion enabled.