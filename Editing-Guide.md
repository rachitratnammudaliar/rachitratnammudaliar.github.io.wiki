# Editing Guide

All content is in `index.html`. Edit it on GitHub (pencil icon) or locally, then commit. The site updates about a minute later.

## Change a profile link

A link appears in up to **four** places. Update all of them, or search engines and phones will see different information:

1. Contact sheet: `<ul class="links">` in `#contact`
2. Profile buttons: `<ul class="profile__actions">` (LinkedIn and GitHub only)
3. Structured data: the `"sameAs"` list in the `application/ld+json` block in `<head>`
4. Contact card: `rachit-ratnam-mudaliar.vcf` (the `X-SOCIALPROFILE` lines)

## Add a course

In `#education`, add a line to `<ul class="tags">`:

```html
<li>Course name</li>
```

## Add a journey step

1. In `#journey`, copy the last `<li>` in `<ol class="chapters">` and edit it.
2. Move `class="chapters__now"` to the newest step.
3. Add a point to the map. See [[Journey Map]] for how coordinates become positions.

## Add a project section

When the first project is ready, add a new sheet after Education:

```html
<section class="sheet" id="projects" aria-labelledby="projects-h">
  <div class="sheet__head">
    <div>
      <p class="sheet__no"><b>04</b> Projects</p>
      <h2 id="projects-h">Projects</h2>
    </div>
  </div>
  <!-- project content -->
</section>
```

Then renumber the later sheets and add `<li><a href="#projects">Projects</a></li>` to the nav.

## Change the photo

Replace both `assets/img/rachit-ratnam-mudaliar.webp` and `.jpg` with square images of the same names (480–600 px). Keep the file names: search engines and the share card use them.

## After any content change

- Update `<lastmod>` in `sitemap.xml`
- Update `"dateModified"` in the structured data
- In Google Search Console, use **URL Inspection → Request indexing**