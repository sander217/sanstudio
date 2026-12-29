# Agensi listing

The fields as resubmitted for review on 2026-12-19 with pack v3.2.0 (listing
835096f8-ed4f-4a36-bfa7-0768fa37c8b9, free; first approved with v3.1.0 as
draft 471344ee-c98e-4c31-995d-b5cb56dd8a04). Update this file whenever the
live listing changes, so the repo and the listing stay in step.
Lengths are checked by `scripts/package-agensi.sh --check`.

## Name (60 characters max)

sanstudio Design Chain

## Summary (300 characters max)

A gated design pipeline for your agent: research why the change is wanted, lock a visual contract, compare three real directions, build a hi-fi HTML mockup reviewed by a fresh context, and hand off a production package. You approve every gate.

## Pricing

Free. Converting to paid later needs a connected payout method and a
confirmation on Agensi; past installs are never charged.

## Categories (up to 3, first is primary)

Branding & Design, Research & Analysis, UX & UI Design

## Tags

branding, research, web-design, ux-research, design-system, design-review,
ui-ux (Agensi adds the category tags itself)

## Description

The first paragraph is plain text on purpose: Agensi shows it as the listing
header, and markdown there renders raw.

A design pipeline for your agent that researches before it designs, offers three real directions, reviews its own mockup with fresh eyes, and waits for your approval at every gate.

**What it does.** Six skills that turn a design request into artifacts you can keep: a research report, a session `DESIGN.md` with tokens and rules measured from your references, three directions that differ in structure (not color), a hi-fi HTML mockup with real content, a review that walks the key tasks and lists P0 to P3 issues, and on the major lane a production package with states, components and a readiness scorecard.

**How it works.** `design-chain` picks a lane (fast, standard, major), a visitor mode (Persuade, Operate, Read, Experience) and an invention scope, then runs the gates in order. Research always comes first. Directions refuse the category's default page. Gate 3 is checked against 50+ craft rules (no dots in chips, no gradient text, generous spacing, chosen fonts) and then reviewed from rendered captures by a context that did not build it. After every gate you reply APPROVE, ITERATE, BACK or STOP; refine verbs such as `bolder`, `quieter` and `distill` give scoped passes.

| Gate | Skill | Output |
|---|---|---|
| entry | design-chain | lane, mode, gate control |
| G0 | research-synthesis | research report with findings and gaps |
| G1 | context-lock | session DESIGN.md (tokens and rules) |
| G2 | direction-lock | three directions and a direction contract |
| G3 | design-lock | hi-fi HTML, captures, review |
| G4 | production-lock | states, components, handoff, readiness scorecard |

**Where it stops.** It designs; it does not write your product code or merge anything. Mockups are proposals, not shipped UI. It does not read or write Figma; give it screenshots or URLs. It uses the tools your agent already has (search, browser, subagents) and records any missing tool as an evidence gap instead of faking it. Your brand stays yours: a `TASTE.md`, `PRODUCT.md` or `.sanstudio/` contract in your project overrides its defaults.

**Credits.** Original pipeline and rules, with a few ideas adapted in new wording from impeccable (Apache 2.0), design.md (Apache 2.0), hallmark (MIT), taste-skill (MIT) and extract-taste (MIT). Full credits and licence texts ship in `NOTICE.md` and `licenses/`.

## See it in action

Keep file paths out of the result text: Agensi turns any filename it finds into
a generated "example file from a real run" card, which this demo is not.

### Request

```text
lane: standard
Our budgeting app's transaction list feels cluttered. Users say they can't find last week's coffee. Screenshot attached. Keep the tab bar. iOS first.
```

### Result

_Illustrative session, abridged. The chain stops after every gate; each block below is one stop, and the user's reply is shown in italics._

```
DESIGN CHAIN READY
  contract: none   product: none   taste: user taste file
  lane: standard (redesign of one screen, approach open)
```

#### G0 Research

| Id | Finding | Confidence |
|---|---|---|
| C1 | Users report trouble finding one past payment | problem: supported (2 quotes); cause: plausible |
| C2 | The list is flat reverse-chronological with no grouping | observed in screenshot |
| Gap | Are people searching for one payment or scanning a week? | decides the direction |

G0 done. Reply APPROVE, ITERATE, BACK or STOP. _APPROVE_

#### G1 Context lock

- Visitor mode: **Operate**. Invention scope: **surface** (existing app look kept).
- Category default to refuse: a flat dated list with category color chips.
- Tokens extracted from the screenshot into the design contract: real hex values, SF Pro, 16px gutters.
- One question: is search already in the app? _"No, add it if it helps."_ _APPROVE_

#### G2 Three directions

| | Direction | Answers | Differs on |
|---|---|---|---|
| A | Day headers with a fact row per day (count, total) | C1 | information architecture |
| B | Grouped by merchant, last visit on top | C1, gap | information architecture |
| C | Search-first, list as results | gap | interaction |

Recommended: A. The familiar version is offered as a quiet option. _"B, with A's day headers."_ The direction contract (idea, look, journey, first screen, signature move, done when) is written to the brief.

#### G3 Hi-fi and review

- A hi-fi HTML mockup in a phone frame, real merchants and amounts, no dots in chips, no bordered cards.
- Anti-slop pass: clean. Captures taken at 390 x 844.
- Independent review: "find last month's coffee spend" walked step by step as a one-thumb commuter, worst step: the month switch, 2 of 3; **one P1**: no empty state for a merchant with no visits this month. Fixed before the user saw the screen. Disposition: ship.

_ITERATE quieter_ tones down the merchant category colors without touching layout, then the review re-runs on the changed area.

**Next steps:** APPROVE to finish, or take it to G4 for a production package (all states, components, handoff).

## Compatibility note

Six SKILL.md folders, one pack. Built for Claude Code; works in any agent that loads SKILL.md folders. Best with web search, image search, a browser tool and subagents. No scripts, no network calls of its own, no Figma or other design-tool account needed.

## Use cases

- Convert raw user feedback into evidence-backed design directions.
- Generate high-fidelity HTML mockups governed by strict visual contracts.
- Automate the creation of production handoff packages with state matrices.
- Turn a screenshot or reference URL into a locked DESIGN.md visual contract with measured values.
- Enforce professional craft rules and brand taste across all UI outputs.

## Permissions

Tools used: Read Files, Write Files, Browser, Network Access.

Required tools and software:

```text
Optional: web search and image search
Optional: a browser tool (renders captures for the review)
Optional: subagents (independent review)
```

Note for buyers: The browser tool renders captures for the review, and
subagents give an independent review. Without them the chain still runs and
says so.

Agensi tools: none. On every upload Agensi guesses paid tools from the files
(it added Google Veo 3.1 and ElevenLabs TTS to v3.2.0, which the pack never
uses) and, on submit, offers more in an "Add tools" dialog. Remove the guesses
and choose "Continue without tools".

Notes: Read and write files: the chain reads your TASTE.md, PRODUCT.md and .sanstudio/ folder, and writes its artifacts (research report, DESIGN.md, HTML mockups, captures, review) to ./sanstudio-output/ in your project, plus a copy of the finished mockup at a path you name and .sanstudio/PRODUCT.md, each only when you ask or agree. Network: only through your agent's own web and image search during research and image sourcing; the pack ships no scripts and makes no network calls itself. Browser: renders the mockup to capture screenshots for the review. It never writes your product code.

## Known limitations

Designs, does not code: mockups are HTML proposals, never your product code. Outside its output folder the chain writes only what you ask for or agree to: a mockup file at a path you name, and a PRODUCT.md when you accept its offer to save one. It stops at every gate and waits for your reply, so it is not a one-shot generator. Output quality depends on the tools your agent has; a missing tool (image search, browser, subagents) is recorded as an evidence gap rather than faked. Gate 4 produces a buildable design spec with an honest readiness scorecard, not shippable code.

## FAQ

**What problem does it solve?**
Agents jump straight to a pretty screen that looks like every other AI screen and ignores why the change was asked for. The chain researches the reason first, locks your visual contract, offers three directions that differ in structure, and has a separate context review the result before you see it. You decide at every step.

**Which agents does it work with?**
Any agent that loads SKILL.md folders; it is built for Claude Code. It needs no MCP server and no design-tool account. It works best when the agent has web search, image search, a browser tool and subagents.

**Can I use my own brand or design system?**
Yes. Put a TASTE.md in your project for colors, type and rules, a PRODUCT.md for durable product facts, or a whole design system in a .sanstudio/ folder (DESIGN.md, QA gates, accepted decisions). Contract values are used exactly; the chain only adds overrides for the current request, and raises any clash with its craft rules for you to decide.

**What is in the pack?**
Six skills (design-chain, research-synthesis, context-lock, direction-lock, design-lock, production-lock) with their reference files: the DESIGN.md format, a guide for measuring reference sites, 50+ numbered craft rules, the review protocol, refine verbs, mobile app patterns, and TASTE and PRODUCT templates. Text only; no scripts.

**Does it work with Figma?**
No. It reads screenshots and URLs and delivers HTML, DESIGN.md, captures and Markdown docs. If you share a Figma link, it asks for screenshots of the frames instead.

## What it does (3-6 items)

1. Runs a gated process from research to handoff and stops for your approval at each gate
2. Checks every mockup against 50+ numbered craft rules, from chip styling to spacing
3. Builds hi-fi HTML mockups with real content that you open in your browser
4. Offers three structurally different directions for new screens and redesigns
5. Writes a developer spec with every state and component when you choose the major lane
6. Uses your brand colors, fonts and product facts from TASTE.md and PRODUCT.md every session

## Who it's for (up to 4 cards)

| Who they are | What they get | A request they could try |
|---|---|---|
| Founders with a new app idea | Move from a fuzzy idea to a researched, reviewed hi-fi mockup before hiring a team. | I want to design a booking app for dog walkers. |
| Product managers needing mockups | Turn project requirements into interactive prototypes and developer handoff files quickly. | Create a hi-fi mockup for our new user dashboard based on these requirements. |
| Marketers building landing pages | Landing pages built around one clear action and real proof, checked against craft rules before you see them. | Design a landing page for my new organic coffee subscription service. |

Agensi's autofill drafts these two sections and the technical details; check
them for overclaims before submitting. Never press "Rewrite with the new
autofill" or "Update my listings": they overwrite the copy above.

## Version history

- 3.3.0 (not yet uploaded): product interfaces get their own craft profile. When Gate 1 declares a work surface (a dashboard, a tool, a sidebar), denser rows, small type steps, tracked group labels and figure columns replace the editorial spacing numbers. A reference the user supplies now outranks the craft style numbers, with every collision recorded. The review scores finish separately from usability, captures with headless Chrome when no browser tool is present, and cannot pass a mockup nobody rendered. Gate 2 adds a component axis (Baseline, Colour-led, Concept) for single components.
- 3.3.1 (not yet uploaded): icons and other symbols read by convention keep the category's familiar pictures (`UI-ICON-002`); Gate 2 varies how they are drawn, not what they depict, and the review runs a labels-off recognition test. A meter or sparkline inside a row must be readable without a legend (`CR-OPERATE-006`). A taste file can ask for finished captures to be shown on a backdrop (`## Showcase`), built after the review and kept out of the mockup.
- 3.3.2 (not yet uploaded): Gate 3 reads only the rules for the surface it is building. The design-lock skill is now a core file plus one surface file each for web pages, mobile apps and Operate work surfaces, so a dashboard run no longer reads the hero, stock photo, logo wall and phone frame rules. Its steps are numbered 0 to 22 in order. No rule changed.
- 3.4.0 (not yet uploaded): rules fit the scenario. The craft rules are now a few floors (contrast, real content, touch targets) plus defaults. Gate 1 states the scenario (who is looking, the device, the distance, how long one look lasts, the surroundings, what changes unattended, what a slip costs) and lists the defaults it changed for it, each with the fact that forces it, under `## Session rules` in the session `DESIGN.md`. The user approves them at the Gate 1 stop, and Gate 3 and the review judge at those values. A phone read while walking, a wall display and an app for unsteady hands no longer have to break a desktop rule to be right.
- 3.5.0 (not yet uploaded): research and directions. With a search tool, Gate 0 now does desk research by default (a real product's own public pages first, then comparable products and the domain facts) and records every source with its URL. Of Gate 2's three directions at least one stands on named references and at least one is the model's own idea, and the review checks that two built directions are different layouts. A redesign keeps the product's name and its own logo file; the brand colour changes only when the user picks a direction that proposed it. With no brand to supply the colour, the category's usual colour needs a reason. Photos of people come from sources that are free to use and a stock person never stands in as a customer (`CR-CONTENT-008`); the dead `source.unsplash.com` fallback is gone. The run ends by printing the full path of every deliverable.
- 3.5.1 (not yet uploaded): fixes from an adversarial review of 3.5.0. The web surface no longer asks for a provisional logo on an existing product. A mockup copied to a path you name inlines its local images, so it opens from there. A brand colour change you pick at Gate 2 is written into `DESIGN.md` and reaches the review; it is offered on a redesign only. Photos of people follow `CR-CONTENT-008` on every image method; the source list leads with a Wikimedia Commons search that returns only unrestricted files, and the size suffix is applied only where it works. The review's layout comparison skips component and convention work and has a stated way to fix a shared layout. The docs say where the chain writes.
- 3.5.2 (not yet uploaded): fixes from a review of 3.5.1. A direction you pick at Gate 2 signs off the nav and form changes its wireframe shows. A colour change you approve outside Gate 2 (an ITERATE sign-off, a brief that names the new colour) is no longer reported as a fault. A picked colour carries its derived tokens, is undone when you pick again, and a pick made after two directions were built is finished at Gate 3. Two built directions with one layout go back to Gate 2 instead of being swapped inside Gate 3. Local images are inlined when the page is built, so the reviewed file is the delivered one. The photo search handles a busy reply, steers toward current photos, checks the size of addresses on other hosts and never uses a named real person as a stand-in. Without a search tool, a component's Baseline stands on convention.
- 3.6.0 (not yet uploaded): panels and corners. Corners now follow the tone of the design as a share of each box (`CR-RADIUS-001`) instead of one fixed card radius. Translucent glass panels are allowed where there is something worth seeing behind them (`CR-GLASS-001`), with a contrast check on the render and a solid fallback. A new reference file gives tested recipes for three panel styles, Glass, Expressive and Precision Dark, and the questions Gate 1 asks to pick one for dashboards and control consoles.
- 3.6.1 (not yet uploaded): fixes from three more test builds of the panel styles. The glass tints now allow for the fill of the controls on them, and there is a light glass recipe with dark text for daylight. Precision Dark has wider surface steps, and its accent stays clear of amber on screens that raise alarms. Corners have an answer for narrow panels and for expressive controls, the style no longer decides the tone, and screens read from farther than a desk size their type by distance.
- 3.6.2 (not yet uploaded): room around text. Padding now grows with the type instead of stopping at a fixed 8px (`CR-SPACE-003`), using the proportions of Material 3 Expressive's button sizes, and a label that fills its box is made smaller before its room is touched. Controls take their width from their text, and labels are tried in the longest language before the review (`CR-SPACE-004`).
- 3.7.0 (not yet uploaded): interaction. Every pressable thing now gets a timed answer for hover, press, result, and open and close (`CR-MOTION-004`). A panel grows out of what opened it and goes back there, a selection is one marker that moves, and changed digits roll (`CR-MOTION-005`). Hover shows the result before the click, and touch gets a pressed look on contact (`CR-MOTION-006`). The `motion` refine verb works through these in order.
- 3.8.0 (not yet uploaded): everything has a job. The review now runs a removal test: it takes at least five things on each screen, a picture, a control and a gap among them, and says what the person loses without each; what has no answer comes off. A picture a rival could show unchanged is replaced (`CR-CONTENT-009`), a control or a printed shortcut that is drawn has to work (`CR-FINISH-003`), and the same relation takes the same gap (`CR-LAYOUT-006`). When the brief leaves the product open, the three subjects everyone reaches for are named and not used, and a set never shows the same kind of main region twice. Light glass panels have their own shadow value, and a taste file's shadow limit no longer collides with glass. Apps that open inside another product (a chat assistant, a code editor) have their own three rules: the interface takes the host's colours, type and corners (`CR-HOST-001`), colour and depth come from the thing the app is about (`CR-HOST-002`), and a suggested change does not look finished until it is accepted (`CR-HOST-003`).
- 3.8.1 (not yet uploaded): review verdicts that get done. Each line of the removal test ends in keep, remove or give it the job, and the word alone decides: whatever is not kept is fixed before the design ships, however small it looked. After the last verdict only small edits to items the reviewer already listed are allowed, each one is listed, and the review does not run again. When no brand fixes the main colour, the colour a category always wears is let go together with its whole family, so blue is not swapped for another blue.
- 3.8.2 (not yet uploaded): different subjects, and a review that shows its limits. When the brief leaves the subject open, a random number picks the line of work, so two runs no longer land on the same few subjects, and the first picture that comes to mind is let go too. A review that keeps everything on a screen has to name the weakest thing there and what the person would lose with it. A serious fault that the last fix round itself caused gets one more repair. A set of separate pieces ("eight sidebars") runs the standard lane, the states Gate 4 adds get their own independent review, and the review score is always marked as the score before fixes.
- 3.8.3 (not yet uploaded): a review that cannot look cleaner than it is. The review ends on one of four words, and the builder copies it instead of choosing its own. A serious fault left open keeps the result at `fix`; the few that only an earlier step can undo travel with the word (`ship, 1 P1 to the user`), and the user reads them first. When a set is asked for as different designs, the plan says how each piece is built, and a set that shares one skeleton is reported as such. The random draw for an open subject now also picks the class inside the industry, because two runs in the same industry kept thinking of the same job.
- 3.9.0 (not yet uploaded): a review without a score. The total out of 40 is gone: it decided nothing, and two reviews of the same task counted it differently. In its place the reviewer takes the two or three tasks the screen exists for, does them step by step as the person most likely to fail, and reports the worst step by name; a step where people give up is a serious fault. The review also puts a competitor's name on the screen and says what turns false, and each direction card has to answer that before anything is built. Contrast, tap targets, overflow and the longest labels are measured on the page and reported in one line. A design that only its builder has looked at can no longer end on `ship`, and the user is told so first. The readiness scorecard names what is not finished in place of a percentage.
- 3.10.0 (not yet uploaded): a fourth style, Physical. The whole screen is one real situation and the data is made of its material: a shelf where a book is as thick as it is long and a lent book is a gap, a hiking map where pressed contour lines become stacked sheets and the sun shows which stretch is in shade. It has a standard for how fine it must look, checked on crops at 3x, and with Blender installed the things are really built, once, and saved as four small maps; the page lights them itself, so any amount, any hour and any lamp comes out of one file of about 1 MB on a phone screen, with live text and controls on top. The place has to make sense, the controls are made of it, and detail is the standard: wood, stone, brass and pots with dents, chips and drips, no two alike, while rows read for their words, like an inbox, stay one plain material. Gate 1 picks it on its own when the job has a situation people know by hand and at least three facts for its material to carry, one of them by light, shadow or size, and leaves it out for dense tables, code and long text, for screens watched for hours and while driving. Without Blender there is a small light kit: draw each layer, give it a height, and one light does the shadows.
- 3.2.0 (submitted 2026-12-19): removes Figma (the pack never reads or writes Figma; a Figma link gets a request for screenshots), and Gate 1 now measures reference sites instead of estimating. Earlier 3.1 fixes: a symlink bug that broke Linux installs, and no hard-coded output paths.
- 1.0 on Agensi (pack v3.1.0, approved 2026-10). Agensi versions only go up, so the listing jumped from 1.0 to 3.2.0 to match the pack.

## Still to add after approval

- Logo, 512 x 512.
- Up to 6 screenshots from a real session (gate prompt and CONTEXT-LOCK block, three directions, hi-fi mockup, review summary, a before and after, the readiness scorecard). Own sessions only.
- Replace the illustrative demo with a real session once the chain has been run end to end.
