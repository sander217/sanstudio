# Visitor mode and invention scope

Gate 1 sets two classifications that every later gate reads. They decide how
ambitious the work should be and how much of it is open for invention. Neither
is a style. A dashboard and a landing page for the same product get different
modes; a new screen in an existing app and a rebrand get different scopes.

## Visitor mode

Pick the mode from the surface being designed, not from the product. A
developer tool's landing page is Persuade; its settings page is Operate; its
docs are Read.

| Mode | Typical surfaces | The visitor succeeds when | Ambition shows as |
|---|---|---|---|
| Persuade | landing page, marketing site, pricing, campaign, onboarding promo | they understand the offer and act | a committed point of view: a world, a demonstration, one working action |
| Operate | app screens, dashboards, editors, admin, settings, tools, forms | they finish a task | precision, consistency, familiar controls, one signature move |
| Read | docs, help, articles, changelogs, reports | they understand something | a calm reading column inside a frame that carries the brand |
| Experience | portfolio, gallery, showcase, game menus, brand moments | they are inside the work | the work leads from the first viewport; the interface recedes |

A surface that mixes modes takes the mode of its first viewport and names the
second one for the section where it applies (a pricing page with a calculator
is Persuade with an Operate section).

### What each mode changes

**Typography register** (`CR-TYPE-002`). Operate and Read are well served by
workhorse UI faces and system stacks (Inter, SF Pro, Roboto, IBM Plex Sans,
Source Sans): on these surfaces they are a chosen answer, not a default.
Persuade and Experience want a face with a point of view; the faces models
reach for first (Inter as display, Fraunces, Playfair Display, Space Grotesk,
DM Sans, Instrument Serif, Outfit, Plus Jakarta Sans) need a reason specific
to this brief, and a subject association ("serif because it is premium") is
not one.

**Color posture** (`CR-COLOR-004`). Operate defaults to Restrained, but color
still does real jobs: the shell (a tinted rail or header), state, data series,
selection, the signature move. A grey screen with one blue button is the
category default without its polish, not restraint. Read is frame-led: the
frame may commit, the column stays calm. Persuade and Experience may take
Committed or Drenched when the brief allows.

**Craft profile.** Operate switches on the `CR-OPERATE` lines in
`craft-rules.md`: rows of 28 to 40px, cards padded 12 to 20px inside a panel,
interface type between 11 and 14px, tracked group labels and figure columns.
Editorial spacing on a work surface does not read as calm; it reads as
unfinished. A spacing number in the taste file follows the same split. These
are starting numbers, tuned on desktop tools worked with a pointer: when the
scenario is something else (a phone in one hand, a wall display, an app for
low vision), Gate 1 changes them under `## Session rules`.

**What the world may supply.** On Persuade and Experience the chosen world can
structure the page. On Operate it contributes typography, color, density and a single signature move; page structure, navigation and controls stay those of the platform, and dressing a work screen up as a terminal or a cockpit is a costume (`CR-MODE-001`). On Read the world owns the frame
(masthead, rail, section openers, how code and tables are set) and never the
reading order or the column.

**What Gate 2 directions vary.**
- Persuade: the world, and how the opening demonstrates the product.
- Operate: the navigation pattern (sidebar, header tabs, command palette), how the screen splits into work zones, which data comes first, density, and where the signature move lives. Never the controls. When the brief is one component, such as the sidebar itself, the directions use the component axis below instead.
- Read: the wayfinding (sidebar tree, tabs, on-page contents), the grid of columns and margins, and how tightly reference material packs.
- Experience: what leads, and how exploration unfolds.

**What the first viewport must do** (Gate 3, checked in the review).
- Persuade: make the offer intelligible, put the task people arrive for on the screen in usable form (a working search, a bookable slot, an add-to-cart button rather than a link to one), and show one thing only this product can prove.
- Operate: the app frame first (navigation, each work zone and its job, the first data a user scans and its states), then the signature move.
- Read: the reader's position, an opening that answers or frames their question, the text column, and the next step.
- Experience: the work itself.

**Self-check.**
- Persuade: the recall test. What could a visitor who saw only the first screen still describe the next day? If the answer is a feeling rather than a thing, the concept is not committed yet.
- Operate: hide the product name. Would a regular user of tools like this recognize it as one, could they finish the task from it, and does it match the category's best on finish while looking like no other?
- Read: does the reader know their position and their next step? With the name hidden, would it pass for a competitor's docs?
- Experience: does the work lead, or the chrome?

## Invention scope

| Scope | When | What is open | Gate 2 |
|---|---|---|---|
| `extend` | a change inside an existing surface: a new section, component, state or field | purpose, content, hierarchy, states, how it joins the surroundings | none; fast lane |
| `surface` | a whole new page, screen or flow inside an established world (a `DESIGN.md`, a `.sanstudio/` contract or coherent production UI) | structure and composition; the world is fixed | directions vary structure only |
| `world` | no visual authority yet, or a redesign or rebrand that replaces the look | the world and the structure | directions vary world and structure |

Rules:
- A missing `DESIGN.md` does not make a project greenfield. A coherent identity
  already in production code is an established world; record it, do not
  replace it.
- **Refinement preserves; redesign replaces.** An `extend` or `surface` job leaves the existing identity, behavior, wording and anything not in scope untouched. A
  `world` redesign keeps product truth, content, function and constraints, and
  treats the old look as evidence of what the product is, not authority over
  what it becomes. Never split the difference by polishing a look you were
  asked to replace.
- `world` scope needs at least the standard lane. An `extend` job never runs a
  direction round.

## The invented subject

Only when the brief leaves the product or the situation to you ("for products
of your choosing"). A real product, or a subject the user named, stays as
given. Pick it before the research, which reads that subject's facts.

1. **Name the usual three.** Write down the three subjects this kind of
   screen is most often shown with: the first ones that come to mind. None of
   them is used.
2. **Draw the line of work, do not choose it.** Past the usual three, every
   run lands on the same next few, so the start has to come from outside your
   own head. Take the last two digits of a random number from the shell
   (`od -An -N2 -tu2 /dev/urandom`), or without a shell of a clock reading. A
   number you thought of is not a draw. It names a division of ISIC Rev. 4,
   the UN's list of industries (47 is retail trade); when no division has it,
   take the next one up. The brief fixes the screen, the draw fixes whose it
   is: whose inbox, whose trip, which clients, which team's tool. Draw again
   only when nobody in that work would ever use this screen, twice at most,
   and record every number. "Dull" is no reason: the everyday job is often
   the better screen.
   When the brief names a product anyone uses (webmail, a car, a booking
   app), the draw supplies the person and what is on the screen that day. The
   product stays one that everybody else could use tomorrow: no control,
   sorting or view that only this trade needs. The shape in step 3 then lives
   in the content.
3. **Draw the class too, then pick by the shape of the data.** Inside one
   division every run thinks of the same job, and told to drop it, of the same
   second one. So write down the classes ISIC puts in the division (its
   four-digit lines, as well as you know them) in order, draw a second number
   and take the class it lands on: the remainder after dividing by how many
   there are, counting from 0. In that class take a real job whose work has a
   shape of its own (its own order, unit, figure or process) that the screen
   can be built around. Records with a name, an
   owner, a status and a date are the shape of every tool, so they are
   nobody's own. It is still a real job: its words and rules can be looked
   up, and someone needs this screen to do it.
4. **In a set, one draw per piece and no shape twice.** A division already in
   the set is drawn again. Give each piece one line with its subject, its
   shape and its main region. When the request is for a component big enough
   to have one (a sidebar, a modal, a table), the main region is what fills
   the component, not the screen beside it: eight lists next to eight
   different charts are one sidebar drawn eight times. Two main regions of
   the same kind are one design whatever the columns and colours say: two
   tables count as the same.
   Change the second subject, not its styling.
5. **The lead picture is part of the pick.** When a picture will lead the
   screen, write down the first one this subject brings to mind, leave it, and
   name another that shows something only this work has.

There is no list of good subjects here on purpose: examples get copied.

```
SUBJECT (invented)
Usual three, not used: [a], [b], [c]
Drawn: [number] [division] · [number] [class]   (one per piece; every number drawn, the used one last)
[subject] · shape: [order, unit, figure or process] · main region: [what it is]   (one line per piece)
Lead picture: [what it shows] · first idea, not used: [what]   (only when a picture leads)
```

## The rut

Before Gate 2 proposes anything on `surface` or `world` scope, write two
lines in the direction brief:

- **Category default:** the page this category always ships (for a fintech
  dashboard: a left nav, four KPI tiles, a line chart, a recent-transactions
  table on white with one blue accent).
- **Predictable opposite:** the reflexive escape from it (the same dashboard,
  dark, with neon accents and glass cards).

Both are the rut. Neither may be one of the three directions. They are named so
everyone can see what the directions are refusing. A panel style Gate 1 picked
with a reason (`skills/design-lock/references/panel-styles.md`) is not the
rut: glass over a live map or a camera has a job, glass cards as a mood do not.
When the style is Physical, the three directions are three different real
situations, each with the facts its material carries.

The main colour the category usually wears belongs to the category default
(for much software it is blue), and its whole family goes with it: blue, green
with teal, red with orange, yellow, purple, or the neutrals. Another shade of
the same family is the same answer. When a brand, a contract, a reference or a
host (`CR-HOST-001`) fixes the main colour, that settles it. When none does,
taking a colour from that family needs a reason from this product, written
where the colour is set.

Also refuse the clusters AI interfaces fall into regardless of subject when
the brief leaves the aesthetic free (`CR-WORLD-001`): an off-white paper ground with a sharp serif headline and a rust or tomato accent; a black screen lit by one electric color with glow; newspaper rules with a slanted serif display and tiny spaced-out monospace captions; neo-brutalist slabs of bright color with black outlines, solid drop shadows and squeezed bold type. Each is legitimate when the brief, `TASTE.md` or a
contract calls for it. Landing in one when nothing called for it means the
direction was not decided.

## Candidate pool and spread

For `world` scope (and `surface` scope when the structure is genuinely open):

1. Name the product's mechanism in one sentence, the audience's real scene,
   and what this first surface must prove.
2. List five to seven concrete things the audience knows by heart: artifacts,
   places, rituals, publications, notations, data graphics, interfaces. For each, a line on why it fits the mechanism and a line describing its look (ground and main colors, type voices, the one signature). Order by
   resonance. On Operate and Read surfaces the candidates still come from
   anywhere in that world; the mode decides how much of each may enter.
3. Spend at most one candidate on the brief's literal metaphor (a product
   called "Harbor" does not need three nautical directions).
4. Choose the three to show by spread, not by rank: one from the top third,
   one from the middle, one from the far end that still holds. The most obvious
   reading never fills all three slots.
5. Pair each chosen candidate with a scope cut (Doable MVP, Ideal, Creative
   Wildcard) so the three differ on both axes.
6. Say where each of the three comes from: at least one stands on named
   references, at least one is your own (direction-lock, Step 3).

Show the full pool in one compact table under the three directions, so the
user can pull a different candidate in by number.

**The familiar version.** Below the three, one quiet line offers the category's usual answer, done well. The user may take it; you never recommend it or rank it against the three. If they choose it, ask which two or three products it should stand next to and hold it to their level of finish.

**The component axis.** A single component (a sidebar, a table, a card) or a
brief about finish rather than structure is the exception. Its three
directions keep the job and the size and vary finish instead: Baseline (the
familiar structure at the level of the category's best, which may be
recommended), Colour-led (one main colour carries the surface) and Concept
(one idea the category does not expect). See direction-lock, Step 3.

**The first idea.** Whatever came to mind first for a direction came to every
other model too. Name it and replace it. Briefs written for other agents carry
no example directions, because examples get copied.

**Convention work.** An icon set, pictograms, map markers or any symbol a
person reads by convention is the other exception, and it runs the opposite
way: the familiar picture is the answer (`UI-ICON-002`). The rut and the
first-idea rule do not apply to its metaphors. Its three directions differ
in drawing (stroke, fill, corners, how state shows), never in what each
icon depicts.

## Direction contract

When the user locks a direction, Gate 2 writes six short blocks, about 150 words in all, into the direction brief and the `---DIRECTION-LOCK---` block.
Gate 3 builds to it and the review checks each block was kept.

- **IDEA:** the single idea this surface is built on, and the usual layout of its category that it rejects.
- **LOOK:** colors, type and component style, described tightly enough that the page is recognizable with every word blanked out. Read the taste file before writing it: LOOK never contradicts `craft-rules.md`, the session DESIGN.md or the taste file's Do's and Don'ts. When those disagree with each other, craft rules win, then the session DESIGN.md (which overrides a taste line only by saying so), then the taste file.
- **JOURNEY:** what the visitor learns, then comes to trust, then does.
- **FIRST SCREEN:** the precise first-screen layout: each element, its size and position, and where the main action is.
- **SIGNATURE MOVE:** the one product-specific device or interaction, named concretely ("delivery status drawn as a tide chart", "the monthly budget laid out like a receipt roll"). If the only trace of the idea is the color scheme, the move is missing.
- **DONE WHEN:** the exit condition for this surface: review disposition `ship`, every craft rule checked, risks named.

The contract is development material. It never goes into the mockup's HTML,
comments, `data-*` attributes or visible copy.

Sources: the visitor modes, invention scope, rut, spread and direction contract
are adapted from impeccable by Paul Bakaus (Apache 2.0), rewritten for a
gated, prose-only chain.
