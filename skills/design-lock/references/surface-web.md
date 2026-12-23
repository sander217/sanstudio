# Gate 3 surface file: web and marketing pages

Read this with `skills/design-lock/SKILL.md` (the core) when Gate 1 declared
a page people scroll and read: a marketing site, a landing page or a product
website, in Persuade, Read or Experience mode. Every section names the core
step it belongs to, and step numbers are the core's. Rules stated in the
core are not repeated here.

A mobile app or an Operate surface has its own surface file. Such a run
opens this file only for "Image Strategy" below, when the core sends it
there. The image plan, the icon plan and the rule on what SVG is for are in
the core (Steps 8 and 9).

---

## Hard layout constraints: web rules (core, top of file)

Rules 2, 5 and 7 are in the core and apply here too. These seven complete
the list under their original numbers.

1. **Hero ≤ 5 elements above fold.** 1 bg, 1 headline, 1 subheadline (optional),
   1 primary CTA, 1 secondary CTA (optional). Everything else scrolls. On Persuade the
   primary CTA may be the working action itself (a search, a short form, a bookable
   slot: `modes.md`), and it counts as one element.

Rule 2 is in the core.

3. **Section gaps at the session's value.** `CR-SPACE-001` is the default (120 to
   176px between sections on a web page) unless `## Session rules` or `## Contract overrides` changed it; never
   under 64px. Alternate dense and spacious sections. Never stack two dense sections back-to-back.

4. **No 50/50 hero splits.** Use 60/40 or 55/45 or full-bleed. 50/50 = generic.

Rule 5 is in the core.

6. **One hero treatment.** Pick ONE: image-dominant, text-dominant, or asymmetric split.
   Do NOT combine full-bleed + overlay + floating cards + info panels.

Rule 7 is in the core.

8. **No eyebrow (web).** The uppercase-tracking label above a headline ("WHY US",
   "HOW IT WORKS", "01 · Capabilities") is banned by craft rule `CR-TYPE-005`. The
   heading carries its own weight. Only when the DESIGN.md explicitly allows labels
   may they appear, and then at most 1 per 3 sections, counted mechanically
   (`text-transform: uppercase` + letter-spacing above an `h2`).

9. **Layout-repetition ban (web).** Across a scrollable page, each layout family
   (full-bleed image, image+text split, centered stack, bento grid, card row,
   horizontal scroll) appears at most ONCE. An 8-section page must use ≥4 different
   families. Same layout twice in a row = generic. (`CR-LAYOUT-005`)

10. **Zigzag cap (web).** Max 2 consecutive image+text split sections. The 3rd
    in a row is a fail — break the rhythm with a full-bleed band, centered stack,
    or data section. (`CR-LAYOUT-005`)

**Self-check after generating HTML (WEB):**
- Screenshot the mockup. Does it look like a shipped product or a design poster?
- Is there one clear hero element or a busy collage?
- Can you remove any above-fold element without loss? If yes, remove it.
- Are all grids justified? (Equal importance = grid. Otherwise = stack or asymmetric.)

---

## Image Strategy: methods (core Step 8)

Claude cannot generate images. Use these methods in order:

### Method 1: image_search tool (PREFERRED)

If `image_search` tool is available in the current runtime, use it to find
contextual photos for each visual slot. This tool returns image URLs that
render directly in `<img>` tags.

For each section that needs an image, construct a specific query:

| Section type | Query pattern | Example |
|---|---|---|
| Hero | "[industry] [scene] professional photography" | "dental clinic modern interior professional" |
| Problem | "[pain point] [context] photo" | "person frustrated waiting room crowded" |
| Solution | "[product/service] in action" | "dentist patient smiling consultation" |
| Feature | skip image, use SVG icon (16-24px) | — |
| Testimonial | only a testimonial the brief supplied: its own photo, or initials (`CR-CONTENT-005`) | — |
| Social proof | no image — text stats or simple SVG logos | — |
| CTA | no image: a solid ground, or a gradient declared under `CR-COLOR-005`, with bold text | — |

A photo of a person needs its source page and its licence, whichever method
finds it (`CR-CONTENT-008`). When image search does not show them, take that
photo from Method 2.

**Embed as:**
```html
<img src="[returned URL]" alt="[descriptive text matching section content]"
     loading="lazy" style="width:100%; height:[N]px; object-fit:cover;
     border-radius: var(--radius);" />
```

### Method 2: a photo that is free to use (FALLBACK)

If image_search is unavailable, find one specific photo with the search or
browse tool the runtime has. Sources, in order:

1. **No copyright (CC0 or public domain).** Wikimedia Commons answers a
   plain request without a key. This search returns only files with no
   copyright restrictions, each with its licence, its page
   (`descriptionurl`) and an address sized near the width asked for
   (`thumburl`):

   ```
   https://commons.wikimedia.org/w/api.php?action=query&generator=search&gsrsearch=[subject]%20haslicense:unrestricted%20filetype:bitmap&gsrnamespace=6&gsrlimit=10&prop=imageinfo&iiprop=url|extmetadata&iiextmetadatafilter=LicenseShortName&iiurlwidth=1400&format=json
   ```

   A reply that carries an `error` object (the search is often "too busy")
   is not an empty result: wait a few seconds and ask again, twice at most,
   then go to the next source. Commons leans on archive scans and old
   postcards. Add a word that pulls toward current photography (`photo`, a
   recent year, or `Unsplash`, which is in the title of the stock photos
   imported from it), and when the results are still archive material, go
   to the next source.

   Openverse searches more collections the same way, but allows ten searches
   a day for each network address without a key. On a 429, stop asking it
   for the day:

   ```
   https://api.openverse.org/v1/images/?q=[subject]&license=cc0,pdm
   ```

2. **Free licence, no credit needed:** Unsplash, Pexels, Pixabay. The
   photographer keeps the copyright; the licence is what allows the use.
   A plain request to them is refused with a bot check, so use them only
   when a browser tool opens their pages normally. Open the photo's own page
   and take the image address it serves.

For every photo:

- Use the address of one photo you looked at. Never guess an id, and never
  write a keyword URL: `source.unsplash.com` was shut down in 2024 and
  returns nothing.
- Look at the photo. One that does not show the section's subject is worse
  than no photo.
- Check the address loads as an image before the capture.
- Record it in the notes: the photo's page URL, the source and the licence.
- A bot check is never worked around, in any tool. When a site shows one,
  use another source.
- People in photos follow `CR-CONTENT-008`. A free licence covers copyright
  only: skip a photo whose title or description names the person, and any
  uniformed or official personnel. A named real person is not a stand-in.

Size the photo in its address. Unsplash and Pexels take
`?w=1400&h=800&fit=crop` on the bare address: drop any query the address came
with first. A Commons address takes no suffix: use the sized `thumburl` the
search returned, as it is. On any other host (an Openverse result on Flickr
or a museum site, a Pixabay address) the suffix does nothing: take the sized
version the photo's own page offers, and check the file is under about 1 MB
before using it.

```html
<!-- Hero (Unsplash or Pexels address) -->
<img src="[photo address]?w=1400&h=800&fit=crop"
     style="width:100%;height:480px;object-fit:cover;" alt="..." />
```

When no photo of the subject can be reached, go to Method 3. Seeded Picsum
(`https://picsum.photos/seed/[slot]/1400/800`) always loads but shows an
unrelated photo, so it fits only a slot where any calm photograph works,
never a person, a product or a place the copy names.

### Social-proof logos — real SVG marks, never plain text

A logo wall built from styled text wordmarks reads as fake. Source real marks:

```html
<!-- Known brand: Simple Icons CDN, any color via /slug/hex -->
<img src="https://cdn.simpleicons.org/stripe/635BFF" width="96" alt="Stripe" />
```

- For an invented brand, generate a simple inline `<svg>` monogram (one letter in a
  circle, two-letter ligature) matching the page style — not a text label.
- **Logo wall = logos only.** No category labels under each logo (`Stripe` + "payments").
- Logos are claims: only brands the brief supplied (`CR-CONTENT-005`).

### NEVER fake a product screenshot with `<div>`s

A "product preview" hand-built from styled `<div>` rectangles (fake dashboards, fake
task lists, fake terminals) is a top AI tell (`CR-CONTENT-006`). Use a real `image_search`
screenshot, a real working mini-component inside the page, or skip the preview and use
photography.

### Method 3: CSS-only (LAST RESORT)

Only use when Methods 1 and 2 both fail or when the section genuinely works
without imagery (CTA, footer, stats).

- Hero: a solid ground, or a gradient declared under `CR-COLOR-005`, with bold typography
- Features: SVG icons (16-24px) + text
- Stats: count-up animation, no photos needed

**NEVER use a gray placeholder rectangle.** If you can't get an image, design
the section to work without one.

### Prototype durability — external-URL risk

A self-contained HTML prototype that pulls its **identity images** (faces, avatars,
the hero) from a live third-party URL (`i.pravatar.cc`, a photo library's image host,
`picsum.photos`) silently breaks offline, on a blocked network, or when the service
throttles — and the empty slots then expose whatever sits on top of them. For any
prototype meant to be **double-clicked, demoed, or archived** (not just screenshotted
once in this session):

- Download the few **identity / hero** images into the session `assets/` folder and
  reference them locally, OR inline them as data URIs. These must survive offline.
  When the user named a file outside the session folder, inline them: a relative
  path does not survive the copy.
- Iconify icons and purely decorative photos may stay as external URLs (stable, cached,
  low-stakes), but say so. On the offline path icons are inline SVG (Step 9).
- **State the offline footprint explicitly** in the handoff: "N images are external
  URLs; open with network or run the bundling step." Don't let the user discover it as
  a broken face mid-demo.

This is about the artifact's robustness, not the product. In the shipped product these
images are real user/CDN content, so the risk transforms into a storage/CDN concern, not
a broken-link one.

---

## Hi-Fi Mockup Generation: web parts (core Step 10)

### Website Hero and Branding

For marketing sites:
- Page-level hero, split-layout, or full-bleed — NOT a giant card
- Header carries the product's own logo file when the product exists (`existing_identity`). Only an invented product gets a provisional wordmark, set in text
- If image-led: let image own real visual area, not a thumbnail

### Section Rhythm — Web (scrollable pages, 3+ sections)

```
Hero: max impact, minimal text, 1 CTA
  ↓ wide gap (top of the session's range)
Value prop / social proof: moderate density
  ↓ tighter gap (bottom of the range)
Features / details: higher density, grid OK
  ↓ tighter gap (bottom of the range)
Trust / FAQ: reduce density
  ↓ wide gap (top of the session's range)
Final CTA: mirror hero energy
```

---

## Anti-Patterns: web entries (core, end of file)

These continue the core list under their original numbers.

2. **50/50 split hero:** The most common AI layout default. Always generic.
4. **Viewport stuffing:** Everything above the fold. Real products scroll.
7. **Collage hero:** Full-bleed + overlay + cards + panels + badges. Pick ONE.
23. **Hero chrome slop:** Version labels (`V0.6`, `BETA`), section-number eyebrows (`00 / INDEX`), decoration text strips (`BRAND. MOTION. SPATIAL.`), fake locale/weather strips. The Step 11 Anti-Slop Pass exists to catch these.
24. **Eyebrow labels:** Any uppercase-tracking label above a heading on a web page, unless the DESIGN.md explicitly allows them (then more than ceil(sections / 3)). The most-violated stylistic tell. Count them mechanically.
25. **Layout-family repetition:** Same section layout twice in a row, or 3+ consecutive image+text splits. An 8-section page using <4 layout families reads as a template.
27. **Div-fake screenshot:** A product preview hand-built from styled `<div>` rectangles (fake dashboard, fake task list, fake terminal). Use a real screenshot, a real mini-component, or photography.
28. **Fake text logo wall:** Social proof rendered as styled text wordmarks, or logos with category labels printed underneath. Use real SVG marks (Simple Icons) or an inline monogram; logos only.
