# Gate 3 surface file: web and marketing pages

Read this with `skills/design-lock/SKILL.md` (the core) when Gate 1 declared
a page people scroll and read: a marketing site, a landing page or a product
website, in Persuade, Read or Experience mode. Every section names the core
step it belongs to, and step numbers are the core's. Rules stated in the
core are not repeated here.

A mobile app or an Operate surface has its own surface file. Such a run
opens this file only for "Image Strategy" below, when the core sends it
there.

---

## Hard layout constraints: web rules (core, top of file)

Rules 2, 5 and 7 are in the core and apply here too. These seven complete
the list under their original numbers.

1. **Hero ≤ 5 elements above fold.** 1 bg, 1 headline, 1 subheadline (optional),
   1 primary CTA, 1 secondary CTA (optional). Everything else scrolls.

Rule 2 is in the core.

3. **Section gaps ≥ 64px on scrollable pages.** 80-120px for landing pages.
   Alternate dense and spacious sections. Never stack two dense sections back-to-back.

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

## Image Strategy: methods and plan (core Step 8)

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
| Testimonial | "professional headshot business portrait" | — |
| Social proof | no image — text stats or simple SVG logos | — |
| CTA | no image — gradient bg + bold text | — |

**Embed as:**
```html
<img src="[returned URL]" alt="[descriptive text matching section content]"
     loading="lazy" style="width:100%; height:[N]px; object-fit:cover;
     border-radius: var(--radius);" />
```

### Method 2: Unsplash direct URL (FALLBACK)

If image_search is unavailable, use Unsplash source URLs directly — **no fetch needed**,
these embed immediately in `<img src="">`:

```
https://source.unsplash.com/[WIDTH]x[HEIGHT]/?[keyword1],[keyword2]
```

Examples:
```html
<!-- Hero: dental clinic -->
<img src="https://source.unsplash.com/1400x800/?dental,clinic,modern"
     style="width:100%;height:480px;object-fit:cover;" alt="..." />

<!-- Person / headshot -->
<img src="https://source.unsplash.com/400x400/?professional,portrait,business"
     style="width:80px;height:80px;border-radius:50%;object-fit:cover;" alt="..." />
```

Keep keywords specific — `dental,clinic,modern` beats `medical`. Use 2-3 keywords max.

**If `source.unsplash.com` returns broken/blank images** (it throttles), fall back to
seeded Picsum — deterministic, never 404s, the seed describes the slot:

```html
<img src="https://picsum.photos/seed/dental-clinic-interior/1400/800"
     style="width:100%;height:480px;object-fit:cover;" alt="..." />
```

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

- Hero: atmospheric gradient + bold typography
- Features: SVG icons (16-24px) + text
- Stats: count-up animation, no photos needed

**NEVER use a gray placeholder rectangle.** If you can't get an image, design
the section to work without one.

### SVG is for icons and data viz ONLY

Never use SVG for hero visuals, people, environments, product depictions,
decorative illustrations, or anything that should be a photograph.

### Prototype durability — external-URL risk

A self-contained HTML prototype that pulls its **identity images** (faces, avatars,
the hero) from a live third-party URL (`i.pravatar.cc`, `source.unsplash.com`,
`picsum.photos`) silently breaks offline, on a blocked network, or when the service
throttles — and the empty slots then expose whatever sits on top of them. For any
prototype meant to be **double-clicked, demoed, or archived** (not just screenshotted
once in this session):

- Download the few **identity / hero** images into the session `assets/` folder and
  reference them locally, OR inline them as data URIs. These must survive offline.
- Iconify icons and purely decorative photos may stay as external URLs (stable, cached,
  low-stakes), but say so. On the offline path icons are inline SVG (Step 9).
- **State the offline footprint explicitly** in the handoff: "N images are external
  URLs; open with network or run the bundling step." Don't let the user discover it as
  a broken face mid-demo.

This is about the artifact's robustness, not the product. In the shipped product these
images are real user/CDN content, so the risk transforms into a storage/CDN concern, not
a broken-link one.

### Section Image Plan

Before generating HTML, plan every visual slot:

```
📸 IMAGE PLAN

| Section | Image Subject | Method | Query |
|---------|---------------|--------|-------|
| Hero | [specific scene] | image_search | [query] |
| Features | SVG icons | — | — |
| Social proof | none | — | — |
| CTA | CSS gradient | — | — |
```

### Icon plan (add to Image Plan table)

```
| Feature card | checkmark, search, calendar | Iconify lucide set | color matches accent |
```

---

## Hi-Fi Mockup Generation: web parts (core Step 10)

### Website Hero and Branding

For marketing sites:
- Page-level hero, split-layout, or full-bleed — NOT a giant card
- Add provisional logo/wordmark in header
- If image-led: let image own real visual area, not a thumbnail

### Section Rhythm — Web (scrollable pages, 3+ sections)

```
Hero: max impact, minimal text, 1 CTA
  ↓ 80-120px
Value prop / social proof: moderate density
  ↓ 64-80px
Features / details: higher density, grid OK
  ↓ 64-80px
Trust / FAQ: reduce density
  ↓ 80-120px
Final CTA: mirror hero energy
```

---

## QA: web line (core Step 17)

Run this line with the core QA checklist.

```
- Layout (web): no annotations on the page, hero ≤5 elements, no unjustified grids,
  section gaps ≥64px, no 50/50 splits
```

---

## Anti-Patterns: web entries (core, end of file)

These continue the core list under their original numbers.

2. **50/50 split hero:** The most common AI layout default. Always generic.
4. **Viewport stuffing:** Everything above the fold. Real products scroll.
7. **Collage hero:** Full-bleed + overlay + cards + panels + badges. Pick ONE.
9. **Generic stock photo:** "Happy people" when section discusses dental procedures.
12. **Missing images:** If image_search fails, use `source.unsplash.com` — not a gray box, not a gradient pretending to be a photo.
23. **Hero chrome slop:** Version labels (`V0.6`, `BETA`), section-number eyebrows (`00 / INDEX`), decoration text strips (`BRAND. MOTION. SPATIAL.`), fake locale/weather strips. The Step 11 Anti-Slop Pass exists to catch these.
24. **Eyebrow labels:** Any uppercase-tracking label above a heading on a web page, unless the DESIGN.md explicitly allows them (then more than ceil(sections / 3)). The most-violated stylistic tell. Count them mechanically.
25. **Layout-family repetition:** Same section layout twice in a row, or 3+ consecutive image+text splits. An 8-section page using <4 layout families reads as a template.
27. **Div-fake screenshot:** A product preview hand-built from styled `<div>` rectangles (fake dashboard, fake task list, fake terminal). Use a real screenshot, a real mini-component, or photography.
28. **Fake text logo wall:** Social proof rendered as styled text wordmarks, or logos with category labels printed underneath. Use real SVG marks (Simple Icons) or an inline monogram; logos only.
