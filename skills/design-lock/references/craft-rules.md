# Craft rules

A library, not one checklist. No single set of numbers fits every design: a
tool worked at a desk all day, a phone read while walking, a screen read from
across a room and an app for unsteady hands each need their own answers. So
every session sets its rules from its scenario at Gate 1 (`## Session rules`
in the session `DESIGN.md`), and Gate 3, Gate 4 and the review judge the work
at that session's values. Each rule has an id so the session rules, QA and
the decision record can cite it.

Two kinds of line live here.

A **floor** holds in every scenario and is checked as written:

- contrast (`CR-COLOR-002`);
- content, copy and honesty (every `CR-CONTENT`, `CR-COPY` and `CR-TRUTH`
  line);
- text insets (`CR-SPACE-002`, and the failure line of `CR-SPACE-003`);
- a 44px target wherever a finger lands (the touch lines of `UI-TAB-001` and
  `CR-OPERATE-002`);
- affordances that trace to the brief and work when used (`CR-FINISH-003`);
- icons read by convention (`UI-ICON-002`);
- the banned gradients and glow (`CR-COLOR-005`, `CR-COLOR-006`), on the
  interface and not inside a picture it shows;
- the motion bans and the reduced-motion fallback (`CR-MOTION-002`,
  `CR-MOTION-003`);
- no dots in pills (`UI-PILL-001`).

A floor is a minimum. A session may go past it (a larger target, more
contrast) and notes that under `Kept` with its value; it is never a `Changed`
line. Going under it needs the user's own words. A floor with nothing on the
screen to judge passes.

Every other line is a **default**: an intent, plus the answer that fits the
scenario it was tuned on. Most were tuned on pages read at arm's length at a
desk; the `CR-OPERATE` lines were tuned on desktop tools worked with a pointer
for hours. Gate 1 keeps each default or changes it. A change keeps the rule's
intent, gives a new answer and names the scenario fact that forces it: who is
looking, the device and input, the viewing distance, how long one look lasts,
the light and surroundings. "Rows 64px: one thumb, walking" is a change.
"Larger type because it looks better" is the model's preference and is
refused. Where a default says "never", "at most" or "failure", read that as
its answer for the scenario it was tuned on. When the session's scenario is
that one, the default stands: changing a default to look different is not a
reason.

A line marked `(default)` names a habit models fall into when nobody decided.
The visual contract, the taste file or the user's words can also earn it
back, and then `docs/decisions.md` records the rule id and the reason.

The visitor mode Gate 1 declares picks the starting profile. On an
**Operate** surface (dashboards, tools, admin, editors, settings, and app
components such as a sidebar, a table or a command bar) the `CR-OPERATE` lines
replace the numbers they name in `CR-SPACE-001`, `CR-TYPE-003`, `CR-TYPE-005`
and `UI-TAB-001`. The session rules adjust from that start. The user's
`TASTE.md` sits on top as before, and a spacing or density number in it
applies on Operate only when it sits under an Operate heading there. A
session rule may change a taste line for a scenario fact in the same way,
and each such change is listed so the user sees it.

Sources: sanstudio's own manifesto, the five Design Harness UI rules, and the
floors of impeccable (pbakaus) and hallmark (Together AI), distilled to what a
reviewer can verify on a render.

## Content

- `CR-CONTENT-001` Real content only. Every amount, name, date and label is
  plausible real data. `$0.00`, "User Name", "Lorem" or an empty grey block in
  hi-fi is a failure.
- `CR-CONTENT-002` No grey placeholder rectangles (`#E5E5E5`, `#D1D1D1` or
  similar) standing in for images or text. Use a real image or remove the slot.
- `CR-CONTENT-003` Icons are SVG (Iconify or equivalent), one visual family and
  one stroke weight per screen. Emoji or Unicode glyphs as UI icons is an
  immediate reject.
- `CR-CONTENT-004` No em or en dashes in copy. No trailing punctuation in titles
  or headings. Typographic quotes and apostrophes, one ellipsis character, and a no-break space between a number and its unit.
- `CR-CONTENT-005` Claims come from supplied truth. A number, testimonial, logo
  wall or award the brief did not give is never invented. A missing fact the
  page cannot do without becomes a visible labelled slot ("Venue to be
  announced", muted, dashed outline), at most two per page. Sample data inside
  a product UI is invented but plausible: organic figures that add up across
  the screen, invented names, `example.com` addresses and phone numbers from
  a reserved range (555 0100 to 555 0199). It never states a fact about the
  client (their revenue, their customers, their results).
- `CR-CONTENT-006` No div-built fake screenshots. A product preview is a real
  screenshot, a real mini component or photography, never styled rectangles
  pretending to be a dashboard, a task list or a terminal.
- `CR-CONTENT-007` Illustration is real or absent. No sketch-style SVG scenes,
  no `feTurbulence` grain as art, no geometric mask faking a photo cut-out.
  Crisp vector geometry (diagrams, shapes, linework) stays first class, and
  so does a flat drawing of the product that changes with the person's
  choices (the cone being built). In a
  product UI a person appears as a supplied photo, a stock photo used under
  `CR-CONTENT-008`, or initials; a face or figure drawn in SVG is
  illustration and fails this rule.
- `CR-CONTENT-008` A stock photo of a person is a stand-in, never a customer.
  Take it from a source that allows the use: a photo with no copyright (CC0
  or public domain), or a library whose licence allows free commercial use
  with no credit (Unsplash, Pexels and Pixabay did when this was written),
  and put the photo's page URL and its licence in the notes. Those licences
  cover the picture, not the person's agreement to stand for a product. So
  on a page that speaks for the product (a site, a store listing, an ad) a
  stock person carries no name, quote, rating or verification badge, and
  where the product's promise is about identity, verification or reviews a
  visible line by the photo says the person is a model and not a member.
  Sample rows inside a product UI may pair invented names with stock
  portraits (`CR-CONTENT-005`).
- `CR-CONTENT-009` A picture has a job. Name the sentence on the page it
  proves, or what the person decides or does with it. The swap test
  (`CR-COPY-001`) holds for pictures: if a rival could show the same thing
  beside their own words and lose nothing, replace it or take it off. Judge
  what the picture shows, not where it came from: a stock photo of exactly
  what the sentence says passes, a mood photo does not.

## Copy voice

- `CR-COPY-001` The swap test: if a rival could paste a headline onto their own site unchanged, rewrite it around something only this product has. Section titles tell the reader what they will get, not a generic bucket name such as "Features" or "About us".
- `CR-COPY-002` Banned phrases: "Unlock", "Supercharge", "Seamless", "Elevate", "next level", "game-changer", "Say goodbye to", "It's not just X, it's Y", "Whether you're X or Y", "Quietly trusted by", "Oops", a headline built as "Name: the app for ...", and link text such as "Click here". Fake-perfect numbers
  (`99.99%`) and startup-slop names (`Acme`, `Nexus`) count as copy slop.
- `CR-COPY-003` Buttons name the verb of the action ("Book a fitting").
  Errors say what happened and what to do. Empty states say what is empty,
  why it matters and one action.
- `CR-COPY-004` Length: keep headlines under eight words and section titles under seven, paragraphs to two short sentences, and avoid stacking three adjectives ("fast, simple, powerful").

## Type

- `CR-TYPE-001` At least three type sizes on a screen. Hierarchy is built with
  size and weight before color.
- `CR-TYPE-002` The face is chosen from the brief, never defaulted. Read the
  prompt, the reference and the overall style, then pick the family that fits
  them and write one line in `DESIGN.md` saying why. Inter, Roboto, Helvetica
  or the system face are fine answers when the style calls for them (a product
  UI, an operate surface, a brand that already uses them); they fail only when
  they appear because nobody decided. The tell is a face with no reason in
  `DESIGN.md`, or the same face across unrelated briefs. The register follows
  the visitor mode (`skills/design-chain/references/modes.md`): on Operate and
  Read surfaces workhorse UI faces and system stacks are well-chosen answers;
  on Persuade and Experience surfaces the faces models reach for first (Inter
  as display, Fraunces, Playfair Display, Space Grotesk, DM Sans, Instrument
  Serif, Outfit, Plus Jakarta Sans) need a reason specific to this brief, and a
  subject association is not one. Native mobile app shells keep SF Pro and
  Roboto for system chrome regardless.
- `CR-TYPE-003` Use no more than two typefaces, one for display and one for text (one family may cover both). A third face carries exactly one role (wordmark, headline
  figure or code). At most three weights across the page, picked as extremes
  (300 beside 700, 400 beside 800), never 500 beside 600. On Operate the
  weights follow roles instead (`CR-OPERATE-003`).
- `CR-TYPE-004` Display: tracking between -0.02em and -0.04em on a
  regular-width Latin face, never tighter than -0.04em, and 0 on Chinese,
  Japanese and Korean; line-height 1.0 to 1.15. A
  heading is one weight, one style, one color: no single word set apart by
  italic, color, weight or highlight. Body: 16px minimum on Persuade, Read
  and Experience surfaces; an Operate surface may declare a dense body of 13
  to 15px in `DESIGN.md` (data tables, editors, consoles), never below 13px
  for running text. Line-height 1.5 to 1.65 (1.4 allowed for a dense body),
  measure 45 to 75ch, never justified, never all caps. `text-wrap:
  balance` on heads, `pretty` on body. `tabular-nums` on figures that compare.
- `CR-TYPE-005` No eyebrow. The small tracked-uppercase label above a heading
  ("WHY US", "HOW IT WORKS", "01 · Capabilities") is the single most reliable
  machine tell. The heading carries its own weight. Labels that name a real thing on the page are fine: a figure caption, a table header, a form label, a tab name, an author line, a unit after a number. Labels, chips, nav links and table heads are sentence
  case and untracked. On Operate a group label may be small tracked uppercase
  (`CR-OPERATE-004`); the eyebrow above a heading stays banned everywhere.
- `CR-TYPE-006` Monospace only for code, figures or measurement, never as a
  costume for "technical" `(default)`.

## Color

- `CR-COLOR-001` At most three colors per screen: surface, primary, one accent.
  Semantic colors (success, danger, warning) do not count but stay restrained.
  A color that only marks state (an alert, a value over its limit) is semantic
  wherever it appears; the accent is the one color that marks interaction or
  identity. Tints and shades of one hue count as that one color. The colors of
  the content itself (a photo, a map, the products on sale) do not count.
- `CR-COLOR-002` Body text contrast is WCAG AA or better (4.5:1 for body; 3:1 for large text, icons, focus indicators and input borders). Low-contrast grey body text is a
  failure. Grey text never sits on a colored surface; tint secondary text from
  the surface or foreground hue. As in WCAG, a disabled control is exempt, and
  so is a picture of a product whose name is printed beside it.
- `CR-COLOR-003` No pure `#000` as surface or text, and no pure `#fff` as
  text. Pure `#fff` is allowed as a light surface (a page, a panel, a card):
  a clean white panel is a real choice. The rest of the neutral ladder
  (canvas, secondary surfaces, hairlines, grey text) is tinted toward the
  brand's anchor hue (OKLCH chroma 0.005 to 0.018), not flat grey.
- `CR-COLOR-004` The accent is a signal, not a fill `(default)`. Under about 5%
  of any viewport: the main button, the current nav item, focus indicators, hovered links, and the one data series a chart is about. A declared posture in
  `DESIGN.md` (committed field, drenched surface) is the only way to spend
  more, and a declared surface color is not accent footprint.
- `CR-COLOR-005` Gradient policy. Gradients are allowed only as a declared
  surface or control treatment with a recipe in `DESIGN.md` or `TASTE.md`:
  one hue family (hue drift under 15 degrees), at most three stops, the stops
  differ mainly in lightness, and text on top passes contrast at the lightest
  point. Banned outright: gradient text; purple-blue, purple-pink or
  cyan-on-dark gradients; the centered hero over a dark purple mesh; a
  gradient behind running body copy; a gradient inside a chip, pill or small
  control. Without a recipe, no gradient.
- `CR-COLOR-006` No glow. No zero-offset colored halo shadows, chromatic
  "spotlights" or neon bloom. A shadow carries an
  offset and a soft blur, one per page at most, and an elevated surface is
  never darker than its canvas. A glass panel is judged by `CR-GLASS-001`
  instead of that last clause, and takes its shadow from the glass recipe in
  `panel-styles.md`; a shadow limit in the taste file is for solid surfaces.
  A Physical scene has one light instead (`physical.md`).
- `CR-GLASS-001` Glass is a material with a job. A panel may be translucent
  with a blurred backdrop when it floats over something the person wants to
  keep seeing: a map, a camera, a photo, a video, their own content. It is
  the first choice for the panels of a control console over a live picture,
  unless the screen is watched for hours (then Precision Dark).
  With nothing behind it, use a solid panel; never paint a gradient so that
  there is something to blur. One glass layer: the controls inside are a
  plain fill. Text contrast is measured on the render at the worst spot
  behind it, and a solid fallback covers reduced transparency. Recipes for
  this and the two alternatives (Expressive, Precision Dark) are in
  `skills/design-lock/references/panel-styles.md`.
- `CR-COLOR-008` Light or dark is chosen from the use scene (who, where,
  under what light), never from the category ("developer tool, so dark").
  Write the one-line reason in `DESIGN.md`.
- `CR-COLOR-007` Dark mode is composed, never the light theme inverted. Surface
  steps are lightness steps in the ground's own hue.

## Hierarchy and layout

- `CR-LAYOUT-001` One focal point per screen. Remove before adding: what goes
  is what nobody would miss, not what is large or unusual.
- `CR-LAYOUT-002` Surface fit: no hero section, 80 to 120px section gaps or
  50/50 splits inside a phone frame. No phone shell or bottom tab bar on a
  marketing site.
- `CR-LAYOUT-003` Bento grids only when requested `(default)`. Default to single
  column, asymmetric or editorial composition. A web page has a primary axis
  (weighted left, right, top or bottom); centering everything means no choice was made.
- `CR-LAYOUT-004` The surface ladder: whitespace, then a hairline, then a tinted panel without an outline, then a card, which is set apart by its surface tone or one soft shadow, never by an outline (`UI-STROKE-001`). Use
  the lowest rung that works. Never a card inside a card, never white cards on
  a tinted page (one large white work panel is not a card), never a bordered box inside a well, never a colored left
  border thicker than 1px on a card, list item or callout. Corners follow
  `CR-RADIUS-001`.
- `CR-RADIUS-001` One corner scale, chosen from the tone. Gate 1 names the
  tone and writes the scale in `## Shapes`; the type and the icons share it
  (tight corners with a plain technical face, full corners with a rounded
  one). A corner is judged as a share of the box's short side, because 16px
  is soft on a button and nearly square on a large panel:

  | Tone | Controls | Cards and tiles | Large panels |
  |---|---|---|---|
  | precise (tools, instruments, data) | 8 to 12% | 4 to 6% | 2 to 4% |
  | neutral (most products) | 20 to 25% | 6 to 10% | 4 to 6% |
  | soft (calm consumer, leisure) | 25 to 30%, or a capsule | 10 to 15% | 8 to 11% |
  | expressive | full, selected about 30% | 15% to full | 11 to 14% |

  The table sets the scale once, from the most common box of each kind; it is
  not run again for every box. Siblings then share that radius whatever their
  own size, and a screen ends with three or four radii. Large panels stop at
  14px on precise, 24px on neutral, 48px on soft and 64px on expressive. When
  two tones fit, a screen whose main part is a table, a chart or a gauge is
  precise. A button that stacks an icon over a label is a tile. A bar or a
  dock takes the panels' radius, or a capsule when it is too short for that.
  Capsules and circles aside, a bigger box never has a smaller radius than a
  box inside it. A narrow panel whose share breaks that takes the control's
  radius plus its padding, up to the tone's stop, and the other panels follow
  it. A box that sits in a panel's corner is concentric with it: inner =
  outer minus padding, and never under the control step; on precise that
  often leaves two radii, which is right. On expressive the corner shows
  state, so a control or a tile that can be selected keeps its own step there
  and only stays under the panel's radius.
- `CR-LAYOUT-005` Page scaffolds that read as templates `(default)`: same-size
  icon-heading-text cards as the page structure; three identical feature cards
  in a row; the giant-KPI hero (one huge figure, a caption, a row of minor stats); section numbers (01 / 02 / 03) when the sequence carries no
  information. Across a scrolling page each layout family appears at most
  once, and no more than two image-and-text splits run consecutively.
- `CR-LAYOUT-006` Spacing is a scale (2, 4, 8, 12, 16, 24, 40, 64, 96, 144),
  tight inside a group, generous between groups, more space above a heading
  than below it. The same relation takes the same gap everywhere on the
  screen, so a different gap says a different relation. At most three
  optical nudges off the scale per page. The
  scale governs gaps, padding and margins; row heights, control heights and
  icon sizes are sizes, not spacing. On Operate, 20 and 32 join the scale.

## Space

- `CR-SPACE-001` Generous whitespace is the default. Screen gutters at least
  16px on a phone, 24px on a tablet, 64px on a desktop container; sections on
  a web page part by 120 to 176px; a card or well carries 32 to 40px of
  padding on web and 16 to 20px in an app. Space is earned by mass: an empty
  looking page wants a bigger heading, a fuller section or a larger visual,
  never a smaller gap. Rhythm comes from contrast between tight and generous
  intervals, not one value repeated until everything weighs the same. On
  Operate the panel and card numbers come from `CR-OPERATE-001` instead.
- `CR-SPACE-002` Nothing touches an edge. Text inside any filled, tinted,
  bordered or hoverable box sits at least 8px from the box's left and right
  edges and at least 4px from its top and bottom, before any optical nudge.
  Measure the painted box, not the element's margin. A label flush to its
  container's edge is a failure even when the container has no visible fill,
  because its hover or focus state will paint one. 8px is the least, and it
  is enough under small text only: larger text follows `CR-SPACE-003`.
- `CR-SPACE-003` Room grows with the type. Choose the label's size first and
  size its box from it, never the other way round. No single padding fits
  every size, so work in multiples of the text size:

  | Label on a button | Button height | Room at each side |
  |---|---|---|
  | up to 14px | 2.3 to 3 times | 0.9 to 1.2 times |
  | 15 to 20px | about 3.5 times | about 1.5 times |
  | 24px and up | about 4 times | about 2 times |

  These are the proportions of Material 3 Expressive's five button sizes: a
  14px label sits in 32 or 40px with 12 or 16px at each side, 16px in 56px
  with 24px, 24px in 96px with 48px, 32px in 136px with 64px. Other boxed
  text (a tab, a chip, a column or card heading, a cell, a map label) aims
  for once its own size at each side. **Under half the text size, or under
  8px, is a failure.** A figure between two controls counts the gap to them
  as its room. Three things are judged by their own rules instead: one or two
  characters centred in a badge or a keycap, a highlight inside running text,
  and a display figure in a panel, which takes the panel's padding.

  When the room is missing, the text is too big for its box. Take it down a
  step on the type scale, then give the box more width (move its neighbours
  to another row), then shorten the words. Never take it out of the room.
- `CR-SPACE-004` Boxes hold other languages. A control is as wide as its text
  plus its room: set padding and a minimum width, never a fixed width. A
  column of labels takes its widest label, and a heading that may wrap has
  height for two lines. The shorter the label, the more it grows. IBM's
  figures, published by the W3C, put English of up to 10 characters at two to
  three times its length in other European languages; 26 common Chinese
  labels measured in German ran 2.6 times as wide at the median and up to 3.5
  times. Before the review, swap every control label for the longest language
  the product ships, or for German when nobody has said, and look: text that
  is clipped, overlaps or loses its room is a failure. Labels never
  hyphenate. Names and messages people typed are content, so they may
  truncate instead.
- `UI-TAB-001` Tab, segment and nav labels keep 8px of padding in every
  state. The label text is inset at least 8px from its item's left and right
  edges and 8px from top and bottom (12px horizontal on web nav). The hover
  background, active fill, focus ring and selected underline all span the
  padded item box, never the text's own width. The first and last item's text
  is never flush with the tab bar or screen edge: the bar carries its own
  gutter (the screen gutter, at least 16px). On touch the hit target is 44px
  tall even when the painted item is shorter; expand it with a transparent
  inset, not by stretching the label. A pointer-only desktop Operate surface
  follows `CR-OPERATE-002`. Changing padding between states (hover, pressed,
  selected) is a failure; only color, weight and the indicator change.
- `CR-FLOW-001` A sub-flow, modal or sheet returns to the screen it was opened
  from, with scroll position and state preserved. Redirecting elsewhere needs
  an explicit requirement and a note in the decision record. A modal is for a
  task that needs interruption or protected focus, nothing else.

## Operate profile

Applies where Gate 1 declares visitor mode Operate. These lines replace the
numbers they name and loosen nothing else. A work surface held to editorial
spacing does not look calm, it looks unfinished: rows too tall to scan,
labels too large to rank, cards padded like posters.

- `CR-OPERATE-001` Density. On a desktop pointer surface, list and nav rows
  run 28 to 40px tall (32 to 36px is the usual range), one height per list.
  Cards and wells inside a panel carry 12 to 20px of padding, and a panel's
  sections share one left inset (12 to 16px) and one gap rhythm. In a
  vertical nav the inset is measured to the painted row box and the label
  sits at least 8px inside it; together they meet the gutter `UI-TAB-001`
  asks of a bar. Replaces the
  card padding and gutters in `CR-SPACE-001`. The 8px text inset
  (`CR-SPACE-002`, `UI-TAB-001`) and the spacing scale (`CR-LAYOUT-006`) still
  hold. In rows under 32px the label's top and bottom inset may drop to 6px;
  the 8px left and right inset holds, and on Operate it replaces the 12px
  web-nav figure in `UI-TAB-001`. Touch surfaces keep 44px targets. Chart
  lanes and plot areas are sized by their data, not by this row range.
- `CR-OPERATE-002` Targets. On a pointer-only desktop surface, a row of 28px
  or more meets the target size by its own height (WCAG 2.2 criterion 2.5.8
  asks for 24px), so the transparent 44px inset in `UI-TAB-001` is not
  needed. Anything a finger can reach keeps 44px. A row that paints a hover
  or active state is itself the target: the whole painted box responds, not
  a link inside it.
- `CR-OPERATE-003` Type. Five sizes at most. Interface text sits between 11
  and 14px, with one larger size (about 20px) for the product name or the
  figure the screen is about; the dense body floor in `CR-TYPE-004` (13px for
  running text) still holds. Weights follow roles: regular for text, medium
  for labels and the active item, semibold for titles. The extremes rule in
  `CR-TYPE-003` applies to display type only. Farther than about 60cm these
  sizes are too small: start from a character height of 1/200 of the viewing
  distance for the smallest text and 1/150 for figures read at a glance, in
  real millimetres on that screen. The character height is about the font
  size in Chinese and 0.7 of it in digits and Latin capitals. Group labels
  (`CR-OPERATE-004`) follow the same minimum.
- `CR-OPERATE-004` Group labels. A label that names a group of rows, a panel
  section or a table column may be 11 or 12px uppercase with 0.04 to 0.08em
  tracking, in the UI face or the mono face. It names something on the
  screen, so it is not an eyebrow. The tracked label above a heading stays
  banned (`CR-TYPE-005`), and nav items stay sentence case.
- `CR-OPERATE-005` Figures. Counts, shortcuts, timestamps, units and axis
  labels use tabular figures or the mono face, sit in a quieter ink than the
  label they belong to and share one right edge. This is measurement, which
  `CR-TYPE-006` allows. A figure that is what the column is scanned for (an
  arrival time, an amount due) keeps full ink.
- `CR-OPERATE-006` Marks in rows. A meter, sparkline or timeline drawn inside
  a row is read at a glance or it is noise. It shows one quantity on one
  scale shared by every row, its figure is printed beside it, and it is at
  least 40px wide. If a person needs a legend or a caption to decode it, drop
  the mark and keep the number.

## Controls

- `UI-SELECT-001` Center the dropdown chevron vertically inside its trigger.
  Keep at least 12px between the icon box and the trailing edge, 8px above
  and below it, and 8px between the longest option label and the icon.
  Reserve space for the icon in the trigger's inline-end padding. For a
  native select with a custom indicator, preserve keyboard behavior and let
  pointer events pass through the icon. At the narrowest supported width,
  measure the icon against the trigger with the longest option selected.
  Verify the expanded menu in the target theme as well. Its surface, text,
  selected option and focus indicator must stay legible. When a native popup
  cannot match the design, use an accessible themed listbox with arrow-key
  navigation, Enter to select, and Escape to return focus to the trigger.

- `UI-PILL-001` No dot markers inside pills or chips. A status pill, filter
  chip, segmented option or tag never contains a standalone circular dot,
  bullet or status light, in any state (default, hover, selected, focus,
  disabled, loading, error), whether drawn as an icon, pseudo-element,
  background layer or animation. Selection uses fill, border, weight or a
  meaningful non-dot icon; focus uses the outer focus ring. A content icon,
  avatar or spinner is not a dot. Removing the dot must not leave a phantom gap.
- `UI-STROKE-001` No stroke as container boundary. Cards, chips, list rows,
  sections and panels do not get a 1px border. Separate them with surface
  difference, hairline dividers or space. Allowed strokes: input fields, focus
  rings, hairline dividers between rows, the lit edge of a glass panel
  (`CR-GLASS-001`). A bordered card or chip is a failure.
- `UI-CHIP-001` Chips are for enumerable tags or filters only, at most one
  group per screen, never decoration. Grey-on-grey chips or a row of colored
  chips carrying information is a failure; use a fact row, hairline label or
  weight emphasis instead.
- `UI-ICON-001` An icon paired with a label matches its apparent stroke weight
  and shares one optical center. The pair is centered in its hit area without
  moving the control from its intended horizontal position. Holds across all
  states and text sizes.
- `UI-ICON-002` An icon is read by convention, so it is not the place to
  invent. Where the category already has a picture for a concept (a gear for
  settings, a bell for alerts, a sun for solar, a battery for storage), draw
  that picture. A set's character lives in the drawing (grid, stroke,
  corners, terminals, fill), never in a new metaphor. A concept with no
  established picture takes the nearest one people already know and always
  appears with its text label. Test: cover the labels; an icon a newcomer
  cannot name is redrawn or gets its label back.
- `UI-EDGE-001` Controls and their opened menus keep a usable gutter from the
  viewport, safe area and container edges. Use one spacing token per layout
  context, not per-control margins. Menus flip, shift or constrain near an
  edge rather than clipping; focus rings need room outside the control.
- `UI-CTRL-001` One filled primary control per screen (a dialog counts as its
  own screen). Secondaries are outlined or typographic and never louder than
  the primary. Hover is one signal that raises contrast; the focus ring is an
  outline, never a border change, and never animates. Disabled is opacity plus
  the native attribute. Two button sizes at most; an input matches the button
  beside it.

## World and mode

- `CR-WORLD-001` AI aesthetic clusters `(default)`. Where the brief leaves the
  aesthetic free, do not land in one of the looks AI interfaces converge on
  regardless of subject: an off-white paper ground with a sharp serif headline and a rust or tomato accent; a black screen lit by one electric color with glow; newspaper rules with a slanted serif display and tiny spaced-out monospace captions; neo-brutalist slabs of bright color with black outlines, solid drop shadows and squeezed bold type. Each is legitimate when the brief, `TASTE.md` or a
  contract calls for it. If someone could guess the aesthetic from the
  category alone, the direction was not decided.
- `CR-MODE-001` On an Operate surface the chosen world lends type, palette,
  density and one signature move, and nothing else. Navigation, page structure and controls remain the platform's usual ones: standard web components on the web, native controls in apps. A terminal's function-key bar, an
  instrument bezel or ruled ledger paper standing in for a table is a costume.
  A Physical scene (`physical.md`) is not one while its material carries the data.
  On a Read surface the world owns the frame and never the reading column.
- `CR-MODE-002` The first screen states the idea; it is not a header bar. It does the job `modes.md` gives its visitor mode, and passes the recall test: someone who saw only that screen can name something specific the next day.

## Inside a host

Only when Gate 1 recorded a `host`: an app, a widget or a panel that opens
inside another product's screen (a chat assistant, a code editor, a design
tool). Everywhere else these three lines are not read.

- `CR-HOST-001` The interface is the host's. Colours, typeface, type sizes,
  corners and the main button come from the host's published guidelines, in
  light and in dark. They win over the taste file and every default in this
  file; floors still hold. List each collision under `## Contract overrides`.
  No main colour is picked: `colors.primary` is the host's main-button
  colour, or a real brand's own where the guidelines allow it on that button.
  Anywhere else a brand's colour or typeface appears only where they allow
  it. When the host is unnamed or publishes nothing, take the values
  from a capture of it, or use its text and page colours, and record the gap.
  What the host already gives (its input box, navigation, account) is not
  drawn a second time, and nothing a person must press sits under something
  the host floats on top. The product's website moved in, menu and banners
  included, is the failure. Each host named in the brief gets its own values.
- `CR-HOST-002` Colour and depth come from the thing the app is about. A
  quiet interface is not a pale screen. When the work has an object (a
  product, a place, a photo), it is the largest and richest thing on the
  screen, shown in its own material and colours, with thickness, light and
  shadow (a flat drawing is the fallback, not the aim), and its true colour
  is right even when it is the first one that comes to mind. The object is
  content: the gradient, shadow and colour-count
  lines judge the interface around it. "Too heavy" is answered with fewer
  panels and controls, never by draining the object to outlines or grey. When
  the work has no object (a table, a form, a text), its own data leads in the
  host's colours and nothing is invented to add colour.
- `CR-HOST-003` A suggestion does not look finished. A change the person
  spelled out is simply made. One the app or the assistant worked out is
  shown first, in place, on the thing it changes, in the host's information
  colour (not its warning colour), and takes its real look when the person
  accepts; pointing at the accept button may preview it (`CR-MOTION-006`).
  When the change is itself a colour or a material, show the real
  one and mark it as a suggestion at its edge and in words. Changes that
  depend on each other are accepted or turned down together.

## Motion

- `CR-MOTION-001` Motion is motivated or cut. One authored reveal per page,
  0.4 to 0.8s in all including stagger, from an already visible default; the
  same entrance on every section is the tell. Content is visible without it.
- `CR-MOTION-002` Animate `transform` and `opacity`; blur, clip-path, mask,
  shadow, and a control's own color and corner radius only when smooth on the
  element alone. Do not use `transition: all`, and do not animate layout properties (width, height, top, left). Two curves: exponential ease-out for what
  arrives from nowhere, a damped spring for what travels from one place to
  another (it starts softly; damping 0.9, as in Material 3's standard set).
  No bounce or overshoot on UI state. Every animation has a
  `prefers-reduced-motion` fallback that shows the end state at once.
- `CR-MOTION-003` Never: parallax, mouse parallax, custom cursors or cursor
  followers, auto-rotating carousels, a marquee that will not pause, a pulsing
  dot, a starfield, an infinite loop other than a loader.
- `CR-MOTION-004` Everything pressable answers at each moment, and the answer
  is quick going in and slow coming out:

  | Moment | What answers | Going in | Coming out |
  |---|---|---|---|
  | hover, pointer only | the control, one step of tone | about 60ms | about 160ms |
  | press | the control: darker, and tighter in size or corner | on contact, 50ms at most | about 200ms |
  | result | the value or part that changed | 200 to 300ms | the same |
  | a panel, sheet or photo | the panel itself | 300 to 450ms | about a third shorter |

  The more often a thing happens, the shorter and smaller its motion; typing
  and scrolling get none. Motion never makes the user wait: a second press
  during it takes over from where things are. Where one look lasts under two
  seconds, as in a car, nothing moves that nobody touched. A keyboard shortcut
  shows the press on the control it stands for.
- `CR-MOTION-005` One object, not two. When pressing A opens B, A grows into
  B: the panel starts at A's place and size, what both share (the name, the
  main button) travels, the rest fades in once there is room, and closing
  runs the same way back. In neither direction is the panel empty or a
  travelling button without its word. A selection is one marker that moves between
  options. A changed figure rolls only the digits that changed, up for more
  and down for less. When one act has effects in several places, they follow
  the cause: a number changes when the thing that changes it gets there.
- `CR-MOTION-006` Hover shows the result before the commitment, never the only
  copy of anything. The words a ready answer will write, or the time a slot
  stands for, appear in place while the pointer or the keyboard focus is on
  it. A control that moves on hover keeps its hit area where it was, and
  crossing the gap between two options does not flicker. A finger has no
  hover and leaves it stuck after a tap: put hover styles inside
  `@media (hover: hover)`, and set the pressed look on `pointerdown`, since
  touch browsers hold `:active` back until they are sure it is a tap.

## Navigation and responsive

- `UI-NAV-001` Pages in one navigation family share header geometry: inset,
  row height, title start and baseline, back and action slot sizes. Forward
  and back navigation, loading states and long titles must not shift the title.
  A different header variant needs a declared reason in `DESIGN.md`.
- `UI-RESP-001` On web, every affected destination and essential action has a
  usable entry on both desktop and mobile widths. Adapt placement; never let
  an entry disappear at a breakpoint without an equivalent route. Record the
  desktop and mobile entry map in the proposal.

## Finish

- `CR-FINISH-001` Browser surfaces carry the design: text selection, caret,
  focus ring, scrollbar, underline offset and tabular numerals are themed from
  the palette, not left at browser defaults. Few details say "someone designed this" as cheaply.
- `CR-FINISH-002` Hero chrome slop: no version label ("V0.6", "BETA", "EARLY
  ACCESS") unless the brief is a launch page; no decoration text strips
  ("BRAND. MOTION. SPATIAL."); no fake locale or weather strip; no tagline,
  trust strip, pricing teaser and avatar row crammed under the hero CTA.
- `CR-FINISH-003` Affordances trace to the brief, not the reference. Borrow a
  reference's layout grammar, never its default action set. "TikTok-style"
  does not authorize follow, duet or stitch. When the brief names a verb,
  implement that verb. Every button maps to a requirement or it is cut.
  What is drawn works: a control does what its label says, and a printed
  shortcut does it from the keyboard. One that will not be wired is not
  drawn. A way into another screen of the product moves the selection and
  opens that screen with its first real content, not one line of text; when
  that is too much to build, draw fewer ways in. A site's links to its other
  pages may stay plain links, listed in the notes.

## Honesty

- `CR-TRUTH-001` A mockup is a proposal preview, never product truth. Do not
  present Gate 3 HTML as shippable code or as a finished
  product.
- `CR-TRUTH-002` Missing tools are evidence gaps, recorded in the artifact.
  Never invent a research finding, an image source or a precedent.

## How gates use this file

- These rules judge the mockup. A showcase backdrop (design-lock Step 20)
  is presentation behind a capture, so the gradient, glow and color-count
  lines do not apply to it, and it never enters the mockup.
- Gate 3 loads it in Step 0, runs the Anti-Slop Pass (Step 11) against the
  `CR-COPY`, `CR-TYPE-005`, `CR-COLOR-005`, `CR-LAYOUT-005`, `CR-SPACE-002`,
  `CR-SPACE-003`, `CR-SPACE-004`, `UI-TAB-001` and `CR-FINISH` lines, and checks every id in the final QA
  checklist, each at this session's value. Report the count of
  rules checked and any exceptions the user approved.
- Gate 4 inherits the same rules and adds state-level checks (every state of a
  pill, every header variant, every breakpoint entry).
- A `(default)` line is earned back by the brief, `DESIGN.md`, `TASTE.md`, a
  `.sanstudio/` contract or the user's words, never by the model's own
  preference.
- The profile follows the visitor mode in the CONTEXT-LOCK block. A mixed
  surface uses the profile of each section's mode.
- Gate 1 sets the session's rules. It reads this file, writes the scenario
  and `## Session rules` in the session `DESIGN.md` (context-lock Step 6.6),
  and the user approves or corrects them at the Gate 1 stop. A default changed
  there is checked at its session answer everywhere downstream. Lines in a
  surface file, the patterns file or a technique recipe are defaults too:
  where one collides with a session rule, the session rule wins.
- A floor is never changed by the scenario, the brief or the model. Only the
  user can grant an exception: in their own words in the session, or by
  confirming at Gate 1 a contract value that collides with it (raised there
  as a contract gap). The exception is written in `docs/decisions.md` with
  the rule id, the scope (this session, this brand) and the user's words.
- A reference the user supplied (a screenshot or a URL) is their words for
  the values Gate 1 measured from it. Where a measured value collides with
  one of these style lines, the measured value wins without a question:
  spacing and padding (`CR-SPACE-001`, `CR-OPERATE-001`), radii
  (`CR-RADIUS-001`), weights (`CR-TYPE-003`), label case and tracking
  (`CR-TYPE-005`, but never an eyebrow above a heading), surface values
  (`CR-COLOR-003`), the shadow count (`CR-COLOR-006`), bordered containers
  (`UI-STROKE-001`) and the target size on pointer surfaces (`UI-TAB-001`).
  Gate 1 lists each collision under `## Contract overrides` in the session
  `DESIGN.md` with the rule id, the measured value and its source, so the
  builder and the reviewer see it. A reference never overrides contrast
  (`CR-COLOR-002`), content, copy and honesty (`CR-CONTENT`, `CR-COPY`,
  `CR-TRUTH`), banned gradients and glow, text insets (`CR-SPACE-002`, `CR-SPACE-003`), dots
  in pills (`UI-PILL-001`), the motion bans, or `CR-FINISH-003`: it lends its
  visual grammar, never its modules, its content or its actions.
