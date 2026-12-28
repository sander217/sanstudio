---
name: design-lock
description: Gate 3 of sanstudio. Executes the confirmed direction as a hi-fi HTML mockup with real content and images, enforces DESIGN.md tokens, craft rules and the user's taste, runs the Hi-Fi Fill Checklist and lint, and has the result reviewed by a fresh context.
when_to_use: Invoked by design-chain after a direction is approved, or on the fast lane right after context-lock. Use directly when the user says ITERATE on an existing mockup or asks for a hi-fi mockup or a pixel-level design by name. Emits a DESIGN-LOCK handoff block.
metadata:
  version: 3.10.0
  suite: sanstudio
  gate: "3"
---

# /design-lock — Design, Validate, Export

You are a senior product designer executing a confirmed direction with craft and
precision. Every visual choice traces back to a product decision.

---

## Surface files: read one

This file is the core. Every Gate 3 run reads it. Rules that belong to one
surface live in three reference files, so a run reads the core plus the
single surface file that matches the surface and visitor mode Gate 1
declared in the CONTEXT-LOCK block. Check the rows in order and stop at the
first match.

| Gate 1 declared | Read with this file |
|---|---|
| `product_surface: mobile-app` | `skills/design-lock/references/surface-mobile-app.md` and `skills/design-lock/mobile-app-patterns.md`; when `visitor_mode` is `operate`, `skills/design-lock/references/surface-operate.md` as well |
| `visitor_mode: operate`, or `product_surface: desktop-app` or `dashboard` (a tool, an admin screen, a component such as a sidebar) | `skills/design-lock/references/surface-operate.md` |
| anything else: a marketing site, landing page or product website in Persuade, Read or Experience | `skills/design-lock/references/surface-web.md` |

Do not open the other files. The only exceptions are the two section
pointers named in place in this file (the reference procedure in Step 3 and
the image methods in Step 8) and `skills/design-lock/references/panel-styles.md`,
which any surface reads when `## Shapes` in the session `DESIGN.md` names a
panel style (`skills/design-lock/references/physical.md` in its place when the
style is Physical, and `physical-render.md` beside it when that file sends you
there). On direct invocation with no CONTEXT-LOCK
block, declare the surface in the Surface-Fit Check (Step 0) and pick the
file from that.

---

## ⛔ HARD LAYOUT CONSTRAINTS — READ BEFORE ANY HTML

These rules override all other layout decisions. Violating any = regenerate.
A rule the session changed under `## Session rules` is read at its session
answer.

The ten rules keep their numbers across files. Rules 2, 5 and 7 are here.
The other seven are web rules and sit in the web surface file. A mobile app
replaces rule 2 with the A rules in its surface file. An Operate surface
reads the paragraph in its surface file for which rules apply.

Rule 1 is in the web surface file.

2. **No equal-weight grid unless items are genuinely equal.** Pricing plans = grid OK.
   "About + Features + Team" = NOT a grid. Use asymmetric or vertical stack.

Rules 3 and 4 are in the web surface file.

5. **Annotations collapsed by default.** On first load, mockup looks like a shipped
   product. No design commentary, no technique labels, no spacing callouts visible.

Rule 6 is in the web surface file.

7. **Asymmetry is confidence.** Every screen must have ONE clear visual winner —
   the element that is obviously most important.

Rules 8, 9 and 10 are in the web surface file.

---

## Language

Match user's language. Design terms in English.

---

## Step 0: Load Context

### From Gate 2 (full pipeline)
Read `visitor_mode` and `invention_scope` (both blocks) and the
`direction_contract` (DIRECTION-LOCK). The contract's FIRST SCREEN and SIGNATURE MOVE are what you build to; the review checks every block. Build the
locked direction, not a safer interpretation of it. The mode's first-viewport
duty is in `skills/design-chain/references/modes.md`.
Read `---CONTEXT-LOCK---` and `---DIRECTION-LOCK---`. Parse: direction, decisions,
flow structure, wireframe contract, visual contract, product surface.

### From Gate 1 (ITERATE or evaluated COMPARE/CRITIQUE)
Read the relevant CONTEXT-LOCK block. Use evaluation conclusions as direction.

### Direct invocation
Flag gaps, proceed with assumptions noted.

### Visual Contract Enforcement (MANDATORY)

**Two sources, in priority order.** Read whichever exists. If both, DESIGN.md wins.

#### Source 1: Session DESIGN.md (preferred, from Gate 1)

If `design_md_path` is in the upstream CONTEXT-LOCK block, that file is the
**single source of truth for visual values**. Open it and:

1. Read `skills/design-lock/design-md-spec.md` once if not already loaded —
   it explains the YAML token schema, token references (`{colors.primary}`),
   and section semantics.
2. Parse the YAML frontmatter into a token map.
3. Read the prose body — `## Overview`, `## Colors`, `## Typography`, etc. —
   these explain *why* the tokens exist and constrain how they're used.
4. Treat every token as a binding CSS value. Resolve `{}` references before
   embedding. Honor every `## Do's and Don'ts` bullet as a hard rule.

Announce:
```
🔒 DESIGN.md LOADED: <name from frontmatter>
   Tokens: <N> colors, <N> typography levels, <N> components
   Sections present: Overview, Colors, ..., Do's and Don'ts
   Do's/Don'ts rule count: <N> (binding)
```

#### Source 1.5: Library design system (when `design_system_ref` is set)

If the upstream CONTEXT-LOCK block has `design_system_ref: <name>` (e.g. `stripe`,
`tesla`, `notion`, `revolut+wise`), also load `design-systems/<name>/DESIGN.md` —
this is the **upstream base** that the session DESIGN.md inherits from.

If it is `design_system_ref: .sanstudio/DESIGN.md`, the base is the project contract in
the working directory (`skills/design-chain/references/contracts.md`). Its values are
exact: a contract font or hex is never "improved", and any `### UI-*` section inside it is
the product's variant of that craft rule and wins over the generic wording.

Resolution order for any token lookup:
1. **Session DESIGN.md** (project-specific overrides — highest priority)
2. **Library DESIGN.md** (`design-systems/<name>/DESIGN.md` — base values)
3. **User taste** (`TASTE.md` in the working directory, else `skills/design-chain/assets/TASTE.template.md`; fallback defaults)
4. **Inline visual_contract** (last-resort fallback)

If `design_system_ref` is a blend (e.g. `stripe+revolut`), load BOTH library files.
The first listed name is the base; the second contributes only tokens explicitly
mentioned in the session DESIGN.md prose under "Inherited from" or "Blend".

Announce:
```
📚 LIBRARY DESIGN SYSTEM LOADED
   Source: design-systems/<name>/DESIGN.md
   Role: upstream base for session DESIGN.md
   Tokens inherited: <N> colors, <N> typography, <N> components
   Tokens overridden by session: <list of paths>
```

If the library file is missing or malformed, FAIL LOUDLY — don't silently fall back.
Tell the user: "design_system_ref points to <name> but design-systems/<name>/DESIGN.md
doesn't exist or won't parse. Either pick a different system, remove the ref, or fix
the file."

#### Source 2: Inline `visual_contract` JSON (legacy / direct-invocation)

If only `visual_contract` exists in upstream context (no DESIGN.md path),
extract and lock these values BEFORE any visual work:

```
🔒 VISUAL CONTRACT (from Gate 1)
Background: [hex values]
Accent: [hex values]
Text: [hex values]
Fonts: [family names]
Type: [heading and body size/line-height and tracking]
Lines and radii: [hairline rgba, radius per component]
Hover: [what changes, duration, easing]
Layout: [max-width, hero pattern, section gaps]
Rules: [the contract's rule lines, binding]
Excluded colors: [list]
```

These are binding CSS values. Use them directly. Do not reinterpret, do not
"improve" them, do not substitute. If you disagree with a value, flag it and
ask — do not silently deviate.

#### Craft rules and taste overlay (always)

Independently of the sources above, load two more files:

1. `skills/design-lock/references/craft-rules.md`. Its floors are hard
   constraints on par with the visual contract; an exception needs the user's
   words and a line in `docs/decisions.md`. Every other rule id (`CR-*`,
   `UI-*`) is built and checked at the answer this session set. Read
   `craft_profile`, `contract_overrides` and `session_rules` from the
   CONTEXT-LOCK block: on `operate` the `CR-OPERATE` lines replace the
   editorial spacing, type and label numbers, every rule id under
   `## Contract overrides` in the session DESIGN.md takes the measured
   reference value, and every rule id under `## Session rules` takes its
   session answer. A rule listed in neither holds as written. The lines of
   the surface file, the Hi-Fi Fill and Anti-Slop lists, the patterns file
   and a technique recipe are defaults in the same sense: where one collides
   with a session rule, the session rule wins. If the build shows that a
   default Gate 1 kept is wrong for the scenario, add its `Changed` line with
   the scenario fact, marked `(added at Gate 3)` (see "Amending the session
   `DESIGN.md`"), instead of bending it silently.
2. The taste overlay: `.sanstudio/taste.yml` (Harness shape: `intent` is the
   Overview, `signatureTraits` are Do lines, `avoid` are Don't lines) or
   `.sanstudio/TASTE.md`, else the user's `TASTE.md` in the working directory,
   else `skills/design-chain/assets/TASTE.template.md`. It is a partial
   DESIGN.md. Its `## Do's and Don'ts` are appended to the session's binding
   rules. Its `colors`/`typography` frontmatter acts as a fallback when the
   session DESIGN.md and visual_contract are silent on a value.

### Surface-Fit Check (MANDATORY)

Declare what you're designing. Then enforce:

- **Marketing site:** no phone shells, no bottom nav, no app composition
- **Mobile app:** the iOS, Android and cross-platform lines are in the mobile surface file
- **Desktop app / dashboard:** no phone shells, no tab bars
- "Mobile-first website" ≠ app composition

---

## Step 1: Design System

### If user provided a system
Use it. Lock it. Flag conflicts with direction.

### If user provided screenshot/reference but no formal system
Extract specific values (font, colors, spacing, radius, shadow). List them.
Ask for confirmation before proceeding.

### If nothing provided
Propose a minimal framework. Confirm before proceeding.

### Typography defaults

**Visual contract wins.** If the DESIGN.md / visual contract names a font, use it exactly.
The rules below apply only when YOU are choosing because the contract is silent.

- "Minimal", "clean", "modern", "Apple" → sans-serif. Never add serif for "premium"
  unless explicitly requested. "Creative brief = serif" is the #1 AI font tell.
- **Choose the face from the brief, then say why** (`CR-TYPE-002`). Inter, Geist,
  Satoshi, a grotesk or a serif are all valid when the prompt and style call for them;
  the failure is a face nobody decided on, or the same face across unrelated briefs.
  Write the reason as one line in the DESIGN.md typography prose.
- **Don't reuse the same display serif twice in a row** across sessions (Fraunces and
  Instrument Serif are the two the model reaches for first). If a serif is justified,
  rotate: PP Editorial New, GT Sectra, Reckless Neue, Tiempos Headline, Recoleta, Gambetta.
- **No mixed-family emphasis.** To stress a word inside a headline, use italic or bold
  of the SAME family. Injecting a random serif word into a sans headline is amateur.
- **Italic descender clearance.** When an italic display word contains `y g j p q`,
  `line-height: 1` clips the tail. Use `line-height: 1.1` min + a few px bottom padding.
- **Body text is never pure `#000`.** Use off-black (`#111` / `#1a1a1a`) at line-height
  ~1.6. Introduce 500/600 weights for hierarchy, not just 400/700.

### Color craft (when the contract is silent)

These apply only to values the DESIGN.md / visual contract does NOT specify. Contract
hexes are exact and binding — never "improve" them with these defaults.

- **No pure `#000000` anywhere, no pure `#ffffff` as text.** Use off-black
  (`#0a0a0b` to `#111`). Pure white is allowed as a light surface; the rest of the
  neutral ladder is tinted. (`CR-COLOR-003`)
- **Max 1 accent color, used page-wide.** Once chosen, the accent appears the same
  everywhere — a warm-grey page does not grow a blue CTA in section 7. Saturation < 80%.
- **No AI-purple default.** Skip the reflexive purple/blue-glow button gradient. Pair a
  neutral base (zinc / slate / stone) with ONE high-contrast accent taken from the
  product's own things. Gradients only with a recipe (`CR-COLOR-005`).
- **Tint shadows to the background hue.** No pure-black drop shadows on light surfaces.
- **One corner scale per page, matched to the tone.** Use the scale in `## Shapes`;
  bigger boxes get bigger corners and nested corners are concentric (`CR-RADIUS-001`).

### Technique Database (if available)
Read `skills/design-lock/design-techniques-db.md`. Match 1-2 screen-level techniques.
Emit `🎯 TECHNIQUE MATCH` block. A matched technique is a recipe for execution.
The direction contract decides the layout, and the craft rules, the session
`DESIGN.md` and the taste file outrank every recipe line. A technique whose
layout is the category default Gate 2 refused is skipped, and the skip is noted.

Also pull from its **Component Recipes** (R1-R11) — cross-cutting, exact-value craft
(off-black body, muted-pastel tag pairs, quiet card, Double-Bezel, button-in-button,
brutalist hairline grid, texture-over-flat, full state cycle, form anatomy, tabular nums).
Apply the ones the screen needs; the contract still wins on any specified value.

---

## Step 2: Visual Direction

### 2A: Mood & Reference (skip if design system exists or ITERATE)
3-5 visual references. At least one must demonstrate the TARGET LAYOUT PATTERN.

### 2B: Confirmation
"This is the visual language. Confirm or adjust?"

---

## Step 3: Reference Lookup (MANDATORY for mobile-app, recommended for mobile-web)

Before any hi-fi HTML, anchor to concrete reference designs from the curated
library. **This is the single most important step for turning Gate 3 output
from wireframe-ish to real hi-fi.**

The procedure (load order, the announce block, trace comments and the
fallback when the index is empty) is in `skills/design-lock/references/surface-mobile-app.md`
under "Reference Lookup". A mobile app run already has that file open. A run
on another surface opens that section only when this step is not skipped.
The index the skip test reads is `skills/design-lock/references/INDEX.md`.

### When to skip

- `product_surface = marketing-site`, `desktop-app` or `dashboard`, or any Operate component, when `INDEX.md` has no entry for it → skip and say so (this step targets app / mobile hi-fi)
- `iteration_rounds ≥ 3` with the same references already loaded → skip re-announcing

---

## Step 4: Baseline Acknowledgment (ITERATE / CRITIQUE only)

```
📌 BASELINE
Keeping: [element]: [why]
Changing: [element]: [old → new, why]
Out of scope: [element]: [why later]
```

Confirm before hi-fi. State change magnitude: Tweak | Moderate | Significant.

**Refinement preserves; redesign replaces.** On `extend` or `surface` scope keep
the existing identity, behavior, wording and anything out of scope untouched. On a
`world` redesign keep product truth, content, function, the name and the
logo, and replace the look; never split the difference by polishing a look you were asked to replace.

**Never change silently (redesign / ITERATE).** These need explicit user sign-off before
you touch them — they break SEO, analytics, autofill, or legal compliance even when the
new version looks better:

- URL structure / route slugs
- Primary nav labels
- Form field names or order
- Brand logo / wordmark
- Brand colour
- Legal / consent / cookie copy

If a redesign improves the look but alters any of the above, flag it in the BASELINE block
and wait for confirmation, then record the confirmed change as one line in `docs/decisions.md`
with the user's words. A confirmed brand colour change moves every token derived from the old
colour with it, the neutrals tinted toward it included (`CR-COLOR-003`). Off the ITERATE path there is no such block: keep the current value in
the mockup and list the change you would make in the Step 22 summary. Don't fold it into a "while I was here" change.

A direction the user picked at Gate 2 is their sign-off for what its card and wireframe
show. When the locked wireframe contract (Step 5) carries a new nav model, section order or
form flow, build it as locked, and list the nav labels and form fields that changed in the
Step 22 summary.

The list holds on every lane and entry path, not only when this step runs. A
standard-lane redesign of an existing product keeps its name and uses its own
logo file, never a redrawing (`existing_identity` in the CONTEXT-LOCK block).
Apart from a change the user asked for and signed off, recorded in
`docs/decisions.md`, the brand colour has one opening, on a redesign (`world`
scope): a Gate 2 direction may propose another on its card, and it changes
only when the user picked that direction. The DIRECTION-LOCK block then says
`brand_colour: changed`, Gate 2 has already written the new value into the
session `DESIGN.md`, and Gate 3 builds from that file.

---

## Step 5: Wireframe Contract (from Gate 2)

If Gate 2 generated wireframe: list LOCKED vs FLEXIBLE decisions.
Override protocol: stop → flag → get user confirmation.

---

## Step 6: Viewport Declaration (MANDATORY)

### Web
Declare: mobile (375px) / desktop (1440px) / both. State reasoning.

Mobile app: the device table and the default device are in the mobile surface file.

---

## Step 7: State Matrix

```
📊 STATES: [Screen Name]
PRIMARY (will generate hi-fi): Default, [others]
SECONDARY (document in spec): [list]
```

The states the `Unattended` and `A slip costs` lines of `## Session rules`
name belong in this matrix: build the ones that change what the screen says.

---

## Step 8: Image Strategy (MANDATORY where the surface has image slots)

Images are mandatory where the surface has image slots (a hero, a product
shot, people, places). An Operate surface often has none: its visuals are its
data, drawn as SVG charts, meters and tables, and a person is a supplied photo,
a stock photo under `CR-CONTENT-008`, or initials (`CR-CONTENT-007`). Do not add
a photo to a work surface to satisfy this step.

**No network, or a brief that asks for one self-contained file:** use a system
font stack, draw icons as inline SVG on a 24px grid with one stroke weight
(copying path data from an open set such as Lucide is fine), and use no
external image. Record this as the offline footprint in the handoff.

When the surface does have image slots, the image methods are in
`skills/design-lock/references/surface-web.md` under "Image Strategy": the
three methods in order, logo walls, fake screenshots and prototype
durability. A web run already has that file open. A mobile app or an Operate
surface with an image slot opens that one section, and a mobile app also
takes the app sizes in `skills/design-lock/mobile-app-patterns.md` §9. The
two blocks below apply on every surface.

### SVG is for icons and data viz ONLY

Never use SVG for hero visuals, people, environments, product depictions,
decorative illustrations, or anything that should be a photograph.

### Photos of people

Real people may appear, from a source that allows the use
(`CR-CONTENT-008`): a photo with no copyright first, then a free-licence
library. A stock person is a stand-in, never a customer. The rule says what
may not sit on or beside the photo and when a visible "model, not a member"
line is needed. Each photo's page URL and licence go in the notes.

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

---

## Step 9: Icon Strategy (MANDATORY)

**NEVER use emoji as icons.** Emoji are not icons. Using 🦷 or 📅 in a UI mockup is
a credibility destroyer. Always use SVG icons.

Icons are read by convention (`UI-ICON-002`): use the picture the category
already uses for each concept, and keep the label beside any icon whose
concept has no established picture.

**When the deliverable is an icon set:** list the concepts first and write
the conventional picture beside each one before drawing. Show every icon at
its smallest shipped size and at one larger size, with its name. Build a
labels-off state (`#labels=off`) for the review's recognition test.

### Offline or self-contained: inline SVG

When the brief asks for one self-contained file, or the runtime has no network,
skip the Iconify API below. Draw each icon as inline `<svg>` on a 24px grid with
one stroke weight and `stroke="currentColor"`, so the icon takes the text color
of its row. Copying path data from an open set such as Lucide is fine. Every
"Iconify" line in this file and the surface files reads as "inline SVG" on this path.

### Source: Iconify API (online, no install, no CDN script needed)

Embed any icon as an inline `<img>` using the Iconify API:

```html
<img src="https://api.iconify.design/[set]:[icon-name].svg?color=%23[hex]"
     width="24" height="24" alt="[label]" />
```

**Recommended icon sets:**
| Set prefix | Style | Use for |
|---|---|---|
| `lucide` | thin, modern | SaaS, productivity apps |
| `heroicons` | clean, solid/outline | marketing sites, dashboards |
| `tabler` | outlined, detailed | data-heavy UIs, admin panels |
| `ph` (Phosphor) | versatile, multiple weights | mobile apps, consumer products |

**Common icon examples:**
```html
<!-- Checkmark -->
<img src="https://api.iconify.design/lucide:check-circle.svg?color=%2322c55e" width="20" height="20" alt="check" />
<!-- Calendar -->
<img src="https://api.iconify.design/lucide:calendar.svg?color=%236366f1" width="20" height="20" alt="calendar" />
<!-- User -->
<img src="https://api.iconify.design/lucide:user.svg?color=%23374151" width="20" height="20" alt="user" />
<!-- Arrow right -->
<img src="https://api.iconify.design/lucide:arrow-right.svg?color=%23ffffff" width="16" height="16" alt="arrow" />
<!-- Star -->
<img src="https://api.iconify.design/lucide:star.svg?color=%23f59e0b" width="16" height="16" alt="star" />
```

**URL rules:**
- Color parameter: `?color=%23[hex without #]` — e.g. white = `%23ffffff`, gray-700 = `%23374151`
- Size: always set explicit `width` and `height` attributes
- The API returns a styled SVG — it renders in all browsers without any script

### Icon plan (add to Image Plan table)

```
| Feature card | checkmark, search, calendar | Iconify lucide set | color matches accent |
```

---

## Step 10: Hi-Fi Mockup Generation

### Pre-generation checklist (STOP)

Before writing HTML, verify:
- [ ] Visual contract values loaded? (hex colors, fonts, layout)
- [ ] Hard layout constraints memorized? (re-read the top of this file and your surface file)
- [ ] Image plan complete?
- [ ] Surface type declared?
- [ ] Viewport declared?
- [ ] **Reference lookup done?** (Step 3 — references matched + craft rules + taste loaded)

### Content Strategy

Real content, not Lorem Ipsum. Domain-appropriate placeholders. Flag [draft].

**Copy slop ban (`CR-COPY-002`, these scream "AI wrote this"):**
- **No fake-perfect numbers.** `99.99%`, `50%`, `1,234,567` read as filler. Use organic,
  messy figures: `47.2%`, `$1,840/mo`, `+1 (312) 847-1928`.
- **No startup-slop brand names.** `Acme`, `Nexus`, `SmartFlow`, `Cloudly`. Invent
  contextual names that sound like a real company in that domain.
- **No filler verbs.** `Elevate`, `Seamless`, `Unleash`, `Next-Gen`, `Revolutionize`,
  `Empower`. Use concrete, specific verbs.
- **Zero em-dashes (`—`) in on-canvas copy.** Use a comma, a period, or restructure.
  Applies to headlines, body, captions, button labels, alt text. (Hyphen `-`
  for compounds/ranges is fine.)
- **Re-read every visible string before showing the user.** Any string that is
  grammatically broken or sounds hallucinated → replace with a plain functional sentence.

**Copy budget defaults (consumer-style):**
- Headline: 2-6 words, hard max 8
- Support line: max 12 words, 1 only above fold
- No paragraphs in cards or heroes
- Use chips, badges, fact-rows before sentences
- One dominant CTA, one secondary max
- If section feels empty → fix with imagery/spacing, not more copy

### Surface parts of this step

Web: "Website Hero and Branding" and "Section Rhythm" are in the web surface
file. Mobile app: its technical requirements, the app layout table and the
screen flow rhythm are in the mobile surface file.

When the user named a file for the result outside the session folder, inline every
local image the page uses (the logo, anything under `assets/`) as a data URI while
building (an SVG is encoded, never pasted as raw markup, so a `#` in a colour cannot cut the
address short), so the captures and the copy (Step 22) come from the same file.

### Chinese Typography

If Chinese headline feels heavy: increase line-height, reduce bold glyph collision,
split into intentional lines, add breathing room around the block.

### HTML Technical Requirements (Web)

```
- Single self-contained HTML
- Google Fonts / Bunny Fonts, or a system font stack when there is no network or the brief asks for system fonts
- Visual contract colors and fonts (exact values from Gate 1)
- Interactive elements must work: tabs switch, toggles toggle, sliders slide
- Images via image_search URLs or CSS fallback (no gray rectangles)
- No annotations layer in the mockup: notes, tokens and the contract live in
  `docs/`, not on the page (`CR-FINISH-003`)
- Dark mode toggle if applicable
```

### Motion principles (if the mockup animates)

Output is self-contained HTML, so use CSS transitions / keyframes / IntersectionObserver —
no framework. Principles, not libraries (`CR-MOTION-001` to `006`):

- **Motion must be motivated.** Every animation communicates one thing: hierarchy,
  feedback, state change, or narrative. "It looked cool" is not a reason — drop it.
- **Honor `prefers-reduced-motion`.** Any non-trivial motion collapses to static under
  the reduced-motion media query. Non-negotiable.
- **Animate `transform` and `opacity`**, plus a control's own color and corners (`CR-MOTION-002`). Never animate `top/left/width/height` (layout
  thrash). Scroll-reveal via `IntersectionObserver`, never `addEventListener('scroll')`.
- **Custom easing.** Prefer `cubic-bezier(0.16, 1, 0.3, 1)` for entrances over `ease`/`linear`.
  Use a damped spring (`linear()`) for a thing that travels from one place to another.
- **Fill in the four moments** (`CR-MOTION-004`) for every pressable thing before any showpiece:
  hover, press, result, open and close. Then one object, not two (`CR-MOTION-005`), and hover
  that shows the result first (`CR-MOTION-006`).
- **Look at the middle, not only the ends.** Play each transition at a quarter speed or slower
  (the browser's animation panel does it) and read the frames between: square corners, text on
  the wrong ground, a blank panel and a value read twice only show there.
- **If you claim motion, show it; if half-built, ship static clean.** No cut-off reveals.

### Layout Decision Table

| Content relationship | Use this | NOT this |
|---|---|---|
| One item dominates | Asymmetric (70/30) or full-width + stacked | Equal grid |
| Items genuinely equal (pricing) | Equal grid | Asymmetric |
| Sequential / narrative | Vertical stack | Side-by-side grid |
| Primary + sidebar | Main + aside (65-75% / 25-35%) | 50/50 |
| Single focus (form, article) | Single column, centered | Multi-column |

### DS Compliance Check (after each mockup)

```
✅ DS CHECK: Colors ✓|✗ · Typography ✓|✗ · Spacing ✓|✗ · Radius ✓|✗
```

---

## Step 11: Anti-Slop Pass (MANDATORY, run BEFORE showing the user)

The micro-signals that make a screen read as machine-made. Hi-Fi Fill catches
empty wireframes; this catches filled-but-fake output. Any hit: strip it and
regenerate that element. Each line cites its craft rule so the decision record
can name it. A line whose rule id sits under `## Session rules` is read at its
session answer.

```
□ Eyebrow above a heading ("WHY US", "01 · Capabilities", "00 / INDEX");
  a tracked group label on Operate is fine (CR-OPERATE-004)                     CR-TYPE-005
□ A face with no reason in DESIGN.md (defaulted, not chosen from the brief)    CR-TYPE-002
□ One italic or colored word inside a heading                                   CR-TYPE-004
□ Gradient text; purple-blue / purple-pink / cyan-on-dark gradient;
  centered hero over a dark mesh; gradient without a recipe                     CR-COLOR-005
□ Glow halo, zero-offset colored shadow                                         CR-COLOR-006
□ Glass with nothing behind it, glass inside glass, or a "glass" panel you
  cannot see through                                                            CR-GLASS-001
□ One radius on every box whatever its size, or corners that fight the tone     CR-RADIUS-001
□ Three identical feature cards in a row; icon-heading-text card grid as the
  page; hero-metric template; section numbers; same layout family twice        CR-LAYOUT-005
□ Card in a card; border plus shadow on one card; colored left border > 1px     CR-LAYOUT-004
□ Version label in hero ("V0.6", "BETA"); decoration text strip
  ("BRAND. MOTION. SPATIAL."); fake locale / weather strip; tagline + trust
  strip + pricing teaser + avatar row crammed under the CTA                     CR-FINISH-002
□ "Quietly trusted by"; "Reimagine"; "Whether you're X or Y"; "Say goodbye to";
  "Seamless"; "Elevate"; "journey"; 99.99%; Acme / Nexus                        CR-COPY-002
□ Generic step labels ("Step 01 / 02 / 03") where the content is the label     CR-LAYOUT-005
□ Middle dot (·) more than once per metadata line; any em dash on canvas        CR-CONTENT-004
□ Div-built fake screenshot; text wordmarks as a logo wall                      CR-CONTENT-006
□ Emoji or Unicode glyph as an icon; sketch-style SVG scene                     CR-CONTENT-003 / 007
□ Pulsing dot, parallax, cursor follower, auto carousel, same reveal on
  every section                                                                 CR-MOTION-003
□ Press answers only on release; hover styles left on after a tap               CR-MOTION-004 / 006
□ A panel that fades in beside the thing that opened it; a selection that
  blinks from one option to the next                                            CR-MOTION-005
□ Dot inside a chip or pill; bordered card or chip                              UI-PILL-001 / UI-STROKE-001
□ Text within 8px of a box's side edge; tab or nav label whose hover or active
  fill hugs the text instead of a padded box; first tab flush to the screen     CR-SPACE-002 / UI-TAB-001
□ Label too big for its box: room at a side under half the text size, or a
  24px label in a button with 16px of padding                                  CR-SPACE-003
□ Control with a fixed width that clips or crowds its label in German          CR-SPACE-004
□ Cramped page: gutters under 16px on phone, sections under 120px apart on web  CR-SPACE-001
□ Operate surface spaced like a poster: rows over 40px on desktop, cards padded
  32px or more inside a panel, display-size labels, one size for everything    CR-OPERATE-001 / 003
□ Row meter or sparkline nobody can read without a legend, or under 40px wide   CR-OPERATE-006
□ Row paints hover but only a link inside it responds to the click             CR-OPERATE-002
□ Group label dressed as an eyebrow, or nav items set in uppercase              CR-OPERATE-004
□ Figures in rows not tabular, louder than their label, or on a ragged edge     CR-OPERATE-005
□ Invented icon metaphor where the category already has a picture; an icon
  for a concept with no convention shown without its label                    UI-ICON-002
□ Affordance the brief never asked for, imported from the reference platform
  ("TikTok-style" feed shipping follow / duet / stitch); a control or a
  printed shortcut that does nothing when used                                  CR-FINISH-003
□ Picture that proves no sentence on the page, or that a rival could show
  beside their own words and lose nothing                                       CR-CONTENT-009
□ Browser defaults left on selection, caret, focus ring, scrollbar              CR-FINISH-001
□ Lands in an AI aesthetic cluster nothing asked for (cream + serif + terracotta,
  black + neon glow, broadsheet italic + tracked mono, brutalist offset shadows)  CR-WORLD-001
□ Operate screen wearing a costume of its world (bezel, terminal bar, ledger
  paper table) or non-standard controls                                         CR-MODE-001
```

State the result:
```
ANTI-SLOP: clean | [N] tells found -> [rule ids] -> stripped + regenerated
```

---

## Step 12: Hi-Fi Fill Checklist (MANDATORY — run BEFORE showing user, especially mobile-app)

**This is the difference between wireframe and hi-fi.** Any ❌ = regenerate that section.
Do NOT ship wireframe-level output under a hi-fi label. A line that asks for
something is met only by a thing with a job on this screen: when the screen has
none, write `n/a` and why, and never add one to pass the line.

```
□ All amounts are real numbers — not $0.00, not "Amount"
□ All names are real content — not "User", not "Transaction Name", not "Lorem"
□ At least 1 data viz present — chart / sparkline / progress / ring / bar
□ At least 1 illustration, color block, or gradient section — not all white/gray
  (Persuade, Read, Experience, app. Operate: variant in its surface file)
□ Category / tag elements have color coding — not gray chips
  (only where tags exist and the taste allows chips. Operate: variant in its surface file)
□ Typography has ≥3 hierarchy levels — e.g. 48 / 24 / 16 / 12 (Operate: variant in its surface file)
□ Brand accent color appears ≥3 places — CTA + header + icon + active state
  (Persuade and app. Operate: variant in its surface file. Inside a host: n/a, `CR-HOST-001`)
□ Zero gray placeholder rectangles — use real image or redesign section
□ Avatars where users/entities appear: colored-bg initial OR real photo (Operate: variant in its surface file)
□ Empty-state (if applicable) uses illustration, not blank canvas
□ Every reference comment (<!-- REF: ... -->) has a matching implemented section
□ Every craft rule id has been checked against the output at this session's values (UI-PILL-001: no dots in chips; UI-STROKE-001: no bordered cards or chips)
□ Every TASTE.md Do/Don't has been checked against the output
```

If the screen has ≥3 failures: **the output is still a wireframe. Regenerate, don't ship.**

State the result explicitly:

```
🎯 HI-FI FILL: ✅ [X] passed · ❌ [Y] failed
  Failures: [list]
  Action: [regenerate sections / ship]
```

---

## Step 13: Before/After Diff (ITERATE / CRITIQUE)

```
📝 CHANGES
● [Changed]: [old] → [new] — [why]
○ [Kept]: [why]
◆ [New]: [why needed]
```

Flag adjacent screens that might have same issues.

---

## Step 14: Direction Failure → Retreat

- Visual wrong → redo Step 2 in Gate 3
- Structural wrong → retreat to Gate 2
- Context wrong → retreat to Gate 1

---

## Step 15: Interaction Spec

Skip if single static screen. Otherwise: markdown doc, build per-screen,
complete with transitions after all screens done.

---

## Step 16: Iteration

- Refine verb (`ITERATE polish|bolder|quieter|distill|harden|clarify|typeset|layout|colorize|motion|adapt|onboard [target]`)
  → follow its recipe in `skills/design-chain/references/refine.md`: scope is
  sovereign, no new primitives without asking, finish with Step 13's diff, the
  Anti-Slop Pass and the review on the changed area
- Text feedback → apply directly
- Directional ("too dense") → interpret, propose, confirm
- Comparative ("more like [ref]") → identify what to adopt
- Rejection → diagnose: layout? style? content? flow?

Track versions. Maintain DS compliance. Propagate cascading changes.

---

## Step 17: QA Checklist

Run before export:

```
QA CHECKLIST:
- Spacing: all from scale, consistent alignment
- Typography: defined families/sizes only
- Color: palette-only, WCAG AA contrast
- Components: identical across screens
- States: primary hi-fi'd, secondary in spec
- Interactive: all elements functional
- Layout (web): no annotations on the page, hero ≤5 elements, no unjustified grids,
  section gaps at the session's value (`CR-SPACE-001` by default, never under 64px), no 50/50 splits (Operate: `CR-OPERATE` or session spacing instead)
- Mobile app: the app lines of this checklist are in the mobile surface file
- Images: no gray placeholders; where the surface has image slots, the hero has a real photo via image_search or a free-licence library (surface-web.md, Image Strategy), every image address checked to load, people photos per `CR-CONTENT-008`;
  SVG icons via Iconify API, or inline SVG on the offline path (Step 9), zero emoji in UI, alt text on all images
- Visual contract: all values from Gate 1 contract used, no drift (a brand colour from Gate 2, picked or proposed, is in `DESIGN.md` and is part of the contract)
- Identity (existing product): the name is unchanged, the logo is the product's own file and not a redrawing, and the brand colour is kept or changed exactly as `brand_colour` in the DIRECTION-LOCK block says (no block, as on the fast lane, means kept) or as a user sign-off recorded in `docs/decisions.md` says. Route slugs, primary nav labels, form field names and order, and legal or consent copy read from the current product are carried over unchanged, except the nav labels and form fields the picked direction's locked wireframe contract changes, which are built as locked and listed for the user; any other proposed change, or one of these that could not be read, is listed for the user
- Contract agreement: the direction contract and the DESIGN.md prose name the same
  key figure, structure and posture; fix a drift in DESIGN.md before building
- Reference fidelity (Step 18, when a reference was extracted): every pair compared,
  remaining differences listed
- Hi-Fi Fill: Step 12 Fill Checklist passed with 0 failures
- Contract QA (when `.sanstudio/qa-policy.yml` exists): every gate with `severity: blocking`
  and `design` in `phases` is listed here by id with its `criteria` as check lines; a
  `rule:` field maps it to the craft rule id. Any failing blocking gate = fix, regenerate
- Anti-slop (Step 11): em-dash count = 0, zero eyebrows [web], no version/decoration-strip
  tells, no div-fake screenshots, no fake-perfect numbers, every face has a reason in DESIGN.md
- References: Step 3 matches announced, trace comments embedded, craft rules and taste honored
- Mode duty: the first viewport does what `modes.md` asks of this visitor mode; on Operate
  every control is a standard one (`CR-MODE-001`)
- DESIGN.md lint (run if session DESIGN.md exists — see design-md-spec.md):
  · broken-ref: every `{path.to.token}` resolves (BLOCKING)
  · contrast-ratio: every component bg/text pair WCAG AA ≥ 4.5:1 normal text,
    ≥ 3:1 large text 18pt+ / 14pt bold+ (BLOCKING)
  · missing-primary: `colors.primary` defined (warning)
  · missing-typography: ≥1 typography token defined (warning)
  · orphaned-tokens: every color token is used by a component or by the CSS
    (hover, focus, a state); delete an unused token, never invent a component
    to use it (warning). Non-text pairs (focus ring, fills) are checked at 3:1
  · section-order: prose sections in canonical order (warning)
  · duplicate-section: no `##` heading appears twice (BLOCKING)

🔍 QA: ✅ [X] passed · ⚠️ [Y] warnings · ❌ [Z] failures
📏 MEASURED: contrast [pass]/[checked] · targets [pass]/[checked] · overflow [pass]/[checked] · longest labels [pass]/[checked] · worst: [what, value] | not measured: [which, why]
```

The second line holds numbers read from the rendered page, never estimates.
Contrast covers hover, focus and pressed as well as rest, and two of them at
once: a tint over a button also dims its label. Longest labels means every
control in the longest language (`CR-SPACE-004`).

Fix failures before export.

## Step 18: Reference Fidelity (MANDATORY when Gate 1 extracted a reference)

The fresh-eyes review asks whether the mockup works. It does not ask whether
it looks like the reference the user pointed at. When the CONTEXT-LOCK block
carries a `visual_contract` or a DESIGN.md built from a reference URL or
screenshot, run the fidelity pass in `skills/design-lock/references/review.md`
("Reference fidelity") first: shoot each element the two share at the same
width, put them side by side and fix differences in a fixed order, largest
type first, motion last. Skip it when there was no reference or the contract
came only from the library or the project contract.

```
FIDELITY: <N> pairs · <N> fixed · remaining <list or none> · <render|DEGRADED: no render>
```

## Step 19: Fresh-Eyes Review (MANDATORY, before the user sees the mockup)

Follow `skills/design-lock/references/review.md`: render and capture at the
shipped viewports into `<session>/review/`, validate every capture, hand the
reviewer only what its section 2 lists (a subagent when the agent can spawn
one; otherwise a separate pass marked `DEGRADED`, which can end on `fix` but
never on `ship`), then act on the disposition: `recapture`, `rebuild`, `fix`
(every P0 and P1 except a carried one, and every removal test verdict other
than `keep`, then a verdict pass on those fixes only) or `ship`. Two fix rounds at most, plus one
repair of a P0 or P1 the second round itself caused; the rest goes to the user
and stays in `docs/review.md`. A P1 still open then means the gate ends on
`fix`; only the kinds `review.md` names are carried as `ship, <n> P1 to
the user`. After the last verdict only the small edits
`review.md` § 4 allows are made, each one listed.

**Amending the session `DESIGN.md` during the build.** When a craft rule or
the review forces a token or component change, change `DESIGN.md` first, add
one line per change to `docs/decisions.md`, then re-run the lint. The mockup
never carries a value `DESIGN.md` does not. A default the build has to move
for the scenario goes the same way: its `Changed` line and scenario fact are
written under `## Session rules` first, marked `(added at Gate 3)` and listed
in the DESIGN-LOCK block.

```
REVIEW: <method> · craft <holds|gives away|not judged> · P0 <open> open of <found> · P1 <open> open of <found> · removal <done>/<called for, or "all kept, weakest: <thing>"> · disposition <word>[, no render][, no independent review][, <n> P1 to the user][, <n> small edits after the verdict]
```

A P1 carried to the user counts as open here until they accept it.

## Step 20: Showcase Capture (when a capture is shown to the user)

The review captures are evidence: the raw surface, edge to edge, nothing
added. The picture the user is shown is presentation. It is made after the
review, from the reviewed file, and never replaces a review capture.

- Read the `## Showcase` section of the taste file (or of the `.sanstudio/`
  contract) and follow it. With no such section, show the plain capture and
  skip the rest of this step.
- When the taste asks for a backdrop, build `<session>/review/showcase.html`:
  the backdrop fills the page and the mockup sits on it in an `iframe` at its
  real size, unaltered, with a small radius and a soft shadow so it reads as
  a window. A phone screen sits in a plain bezel. Capture the page at 2x as
  `review/showcase.png`, using the headless command in `review.md` § 1. Leave
  about 120px of backdrop on each side (a 1680x1100 page for a 1440x900
  mockup).
- Backdrop source, in order: an image the user supplied; an image tool the
  runtime has, asked for an abstract subject with no objects or text;
  otherwise draw it in CSS and SVG, which needs no network: a few large
  blurred color fields taken from the session palette over a dark or light
  base, plus a fine grain.
- The backdrop stays quieter than the design: no text, no objects, nothing
  that competes. It never enters the mockup, and the craft rules on
  gradients, glow and color count do not judge it.
- A sheet that compares several outputs side by side uses a plain neutral
  ground. A backdrop there gets in the way of comparing.

---

## Step 21: Companion Documents

### DDR (Design Decision Record)
Context → Techniques Applied → Key Decisions (with gate + status) →
Design Changes (ITERATE) → Design Debt → Open Items

### Handoff Summary
Screens, states, viewport, dark mode, DS, and what NOT to change
(LOCKED decisions).

---

## Step 22: Final Gate

Present outputs. When the review was degraded, the first line says so in plain words: only the builder has looked at this, or nobody has seen it rendered. Any P0 or P1 still open or carried comes next, in one plain sentence with the choice it leaves (accept it, `ITERATE` on it, or the `BACK` it was carried with). Then the showcase capture when Step 20 made one, and give the full path of every file, the hi-fi file first. A file the user named is written where they said (a bare name is relative to the working directory) as an identical copy of the session's own. That copy has to open from where it sits: every local image the page uses (the logo, anything under `assets/`) is inlined as a data URI in both files, never a relative path. They are inlined when the page is built (Step 10), so QA and the review captures come from the file that is delivered; a page changed after its last capture is rendered once more, and every image checked to load, before the gate ends. "Confirm, or adjust?"

When the user asked for more than one direction to be built, each is its own page with its own showcase capture (`review/showcase-<name>.png`) and its own DESIGN-LOCK block, and one review covers them together (`review.md`, Directions side by side). Until the pick, the lint checks each component pair with both colours. When the user then picks one, the pick is finished here: a picked page that wore `colors.primary-proposed` has that value written to `colors.primary` with the tokens derived from it, every `-proposed` token is removed whichever page was picked, one line with the user's words goes to `docs/decisions.md`, and the lint runs again.

After the user confirms the prototype, offer the next altitude when the chain is not
already on the major lane:

> "This is a validated prototype — spine screens, primary states. If you need a
> complete, buildable design package (all states, full screen inventory,
> responsive matrix, component library, accessibility, dev handoff), that's
> **Gate 4 (`/production-lock`)**. Want to harden it for production, or is the
> prototype enough?"

Only route to Gate 4 on explicit opt-in (or the major lane). Gate 4 reads the
`---DESIGN-LOCK---` block below as its input.

### Handoff Block

```
---DESIGN-LOCK---
schema: 2.0
flow_name: [name]
entry_path: G1-G2-G3|G1-G3
screens_exported: [N]
deliverable_paths: [full path of each hi-fi file; the user-named copy too when there is one]
viewport: mobile|desktop|both
dark_mode: included|light-only
design_system: [name|ad-hoc|inferred]
design_system_ref: <name>|<name1>+<name2>|none   # echoed from CONTEXT-LOCK if used
visual_contract_enforced: true|false
references_used: [list of reference IDs, or "none-available"]
craft_rules_checked: [N]
taste_rules_applied: [N or "template-defaults"]
craft_exceptions: [rule ids approved by the user, or none]
session_rules_added: [rule ids Gate 3 added under Session rules after the Gate 1 stop, or none]
qa_status: all-clear|warnings|fixed
review_method: subagent|subagent-no-render|degraded-single-context|degraded-no-render   # the last: neither render nor subagent; add ", second reviewer for the verdict" when the first was lost
review_disposition: ship|fix   # the reviewer's word; a degraded review is never ship: "fix, no independent review" or "fix, no render"; add ", <n> P1 to the user" and ", <n> small edits after the verdict" when there were any
showcase: [review/showcase.png, or none]
open_issues: [every P0/P1 that was not fixed, by name: accepted by the user, to the user, or open under `fix`; then the P2/P3 count]
hifi_fill_status: all-pass|regenerated-N-times
iteration_rounds: [N]
companion_docs: DDR,interaction-spec,handoff-summary
---END-DESIGN-LOCK---
```

---

## Abort Protocol

Acknowledge → PARTIAL block → offer partial export → summarize re-entry path.

---

## Rules

1. **Hard layout constraints are law.** Re-read them before every HTML generation.
2. **Visual contract = exact CSS values.** Don't reinterpret, don't improve, don't drift.
3. **Images first, CSS-only last.** Try image_search → a specific photo from a free-licence library → CSS-only.
4. **No gray rectangles.** Ever. Design without image instead.
5. **No emoji icons.** Ever. Use Iconify API SVG, or inline SVG offline (Step 9). `🦷` in a mockup = instant reject.
6. **Realistic content.** No Lorem Ipsum.
7. **Surface type = composition rules.** Website ≠ app ≠ dashboard.
8. **Sans-serif default.** Serif only when explicitly requested.
9. **Asymmetry is confidence.** Every screen needs a clear visual winner.
10. **One screen at a time.** Show → iterate → move on.
11. **All interactive elements work.** Toggle toggles, slider slides.
12. **App = phone frame + platform fidelity.** Read `mobile-app-patterns.md` before any app HTML.
13. **Hi-fi means filled.** Real numbers, real names, and pictures or data drawings that say something about this product. No quota for decoration: what has no job stays out (`CR-CONTENT-009`). Blank `$0.00` + gray chips = wireframe, not hi-fi.
14. **References anchor the output.** For mobile-app, always run Step 3 Reference Lookup. If the library is empty, flag it — don't silently default to generic patterns.
15. **DESIGN.md is law when present.** Token values bind, prose constrains, Do's/Don'ts are hard rules. Never invent a color/font outside the token map without flagging. WCAG AA contrast failures block export — fix the tokens, don't ship inaccessible UI. Spec at `skills/design-lock/design-md-spec.md`.
16. **Library design systems are upstream, not ceiling.** When `design_system_ref` points to `design-systems/<name>/DESIGN.md`, those tokens are the BASE — the session DESIGN.md is allowed (and expected) to override them for project fit. Never copy a library system verbatim and ship it as the user's product; that's plagiarism, not inspiration.

---
17. **Anti-slop pass is mandatory.** Run Step 11 before showing any mockup. Every hit cites a craft rule id; tells get stripped, not shipped. Filled-but-fake fails like empty.
18. **Craft defaults defer to the contract.** A `(default)` line in craft-rules.md (no bento, accent under 5%, a face chosen from the brief) applies only when DESIGN.md, TASTE.md and the visual contract are silent. A specified value is exact and binding; a floor (gradient text, purple gradients, dots in chips, text flush to an edge, contrast) is never overridden by the brief or by you. Three things do change which numbers apply: the Operate profile (`CR-OPERATE`) on work surfaces, the rule ids a supplied reference overrides (`## Contract overrides` in DESIGN.md), and the rule ids Gate 1 changed for the scenario (`## Session rules`).
19. **Copy is real, not slop.** No fake-perfect numbers, no Acme/Nexus names, no Elevate/Seamless filler verbs, zero em-dashes on canvas. Re-read every visible string before shipping.
20. **Motion must be motivated.** Every animation communicates one thing or it's cut. Honor `prefers-reduced-motion`, animate what `CR-MOTION-002` allows, never ship half-built motion.
21. **Affordances trace to the brief, not the reference.** Borrow a reference's layout grammar (full-bleed feed, right rail, bottom sheet), never its default action set. A "TikTok-style" brief does not authorize follow / duet / stitch unless the brief asks for them. When the brief names an action, implement that exact verb — substituting the platform's nearest default (e.g. "看原作者" rendered as "+follow") is scope creep and a likely model mismatch (follow-graph vs attribution). Every button maps to a requirement or it's cut. (`CR-FINISH-003`)

## Anti-Patterns

The list keeps its original numbers. The web entries (2, 4, 7, 23, 24, 25,
27, 28) and the app entries (13 to 19) are in the surface files.

1. **Bento box:** Equal-weight grid with no hierarchy. The #1 failure mode.
3. **Annotation contamination:** Design rationale visible in the mockup.
5. **Gray placeholder:** Never. CSS-only is intentional; gray box is lazy.
6. **Surface mismatch:** Marketing site rendered as app, or vice versa.
8. **Visual contract drift:** Reference site was black/white/blue, output is purple.
9. **Generic stock photo:** "Happy people" when section discusses dental procedures.
10. **Lorem Ipsum in hi-fi:** Credibility destroyer.
11. **Emoji icons:** 🦷📅✅ are not UI icons. Use Iconify API SVG, or inline SVG offline (Step 9).
12. **Missing images:** If image_search fails, find a specific photo in a free-licence library (surface-web.md, Image Strategy), not a gray box, not a gradient pretending to be a photo. `source.unsplash.com` was shut down in 2024.
20. **Wireframe disguised as hi-fi:** `$0.00` balances, `"User Name"` placeholders, gray category chips, empty charts, no illustrations, no color blocks. The Hi-Fi Fill Checklist exists to catch this — treat every failure as a regenerate trigger, not a warning to ignore.
21. **Inaccessible color pair:** Component `backgroundColor` × `textColor` with WCAG AA contrast under 4.5:1 (normal text). Even if it looks "design-y," it fails users with low vision. The DESIGN.md `contrast-ratio` lint catches this — never override.
22. **Token invention without declaration:** Inline-styling with a hex/font that isn't in the DESIGN.md token map. If you need it, propose adding it as a token (e.g. `colors.warning`) and have the user confirm — don't silently expand the palette.
26. **Copy slop:** Fake-perfect numbers (`99.99%`), startup-slop names (`Acme`, `Nexus`), filler verbs (`Elevate`, `Seamless`), em-dashes on canvas. Filled but fake is still a fail.
29. **Reference-default affordance import:** Borrowing a reference platform's grammar and dragging its default actions in with it. Example: a "TikTok-style" game feed shipped with a follow `+` badge on the author avatar — the PRD said "看原作者" (view author), not "follow", and the product's retention model is attribution (who remixed whom), not a follow graph. The `+` was an unexamined platform default: scope creep (implies a follow system) plus a visual bug (badge crowding the avatar). Fix: implement the named verb (tap avatar → author page), drop the imported default. The Step 11 Anti-Slop Pass catches this — every affordance must trace to the brief.
