# Inspect Mode

Press **Inspect** in the header, or the **I** key, to see how the page is built. Press **Esc** or **Close** to leave. A link ending in `#inspect` opens the page with it already on.

## What it shows

**Blueprint labels.** Key elements get a dashed outline and a note explaining them, taken from each element's `data-inspect` attribute. For example, the heading says it matches the structured data, and the photo says it is a 34 KB WebP with a fixed size.

**A live report**, measured from the page as it loaded in your browser:

| Field | Source |
|---|---|
| Transferred | Navigation and Resource Timing APIs |
| Requests | Number of loaded resources |
| Other servers | Requests to any host other than this site (should be 0) |
| Loaded in | Time until the load event |
| Elements | Count of HTML elements |
| Structured data | Types parsed from the JSON-LD block |
| Security policy | Read from the CSP meta tag |

## Adding a label

Add a `data-inspect` attribute to any element:

```html
<div data-inspect="&lt;div&gt; what this is and why">…</div>
```

Write `<` and `>` as `&lt;` and `&gt;` inside the attribute.