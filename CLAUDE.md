# sanstudio v3, Design Chain

One entry point, five gates, a stop at every gate. A design request plus evidence goes in; research, a locked visual contract, meaningfully different directions, a hi-fi mockup and, on the major lane, a production package come out.

## Skills

```text
skills/
├── design-chain/              # Entry point. Picks the lane, runs the gates, stops for the user
│   ├── SKILL.md
│   ├── references/lanes.md    # fast / standard / major
│   ├── references/control.md  # APPROVE / ITERATE / BACK / REVIEW / STOP
│   ├── references/modes.md    # visitor mode, invention scope, the rut, candidate spread, direction contract
│   ├── references/refine.md   # ITERATE verbs: polish, bolder, quieter, distill, harden, ...
│   ├── references/contracts.md # .sanstudio/ project contract folder
│   └── assets/                # TASTE.template.md, PRODUCT.template.md
├── research-synthesis/        # Gate 0: why, evidence, gaps. Runs on every lane
├── context-lock/              # Gate 1: who, what, visual contract, session DESIGN.md, session rules
│   └── references/measure.md  # browser snippets that measure a reference URL or screenshot
├── direction-lock/            # Gate 2: three directions tied to findings
├── design-lock/               # Gate 3: hi-fi HTML, lint, QA, fresh-eyes review
│   ├── design-md-spec.md
│   ├── design-techniques-db.md
│   ├── mobile-app-patterns.md
│   ├── svg-patterns.md
│   └── references/
│       ├── surface-web.md         # Web and marketing pages: hero rules, image methods, logo walls, section rhythm
│       ├── surface-mobile-app.md  # Mobile app: A rules, device table, reference lookup, app QA lines
│       ├── surface-operate.md     # Operate work surfaces: which layout rules apply, checklist variants
│       ├── panel-styles.md        # Glass, Expressive, Precision Dark: when each fits, recipes, checks
│       ├── physical.md            # Physical, the fourth style: the screen is one real situation; finish, four ways to make it
│       ├── physical-render.md     # Physical built in Blender: parts, a sample scene, values
│       ├── physical-light.md      # The default way: four small maps, lit in the page by its own program
│       ├── physical-detail.md     # Things that stand on a shelf: wood, stone, brass, pots, no two alike
│       ├── physical-kit.md        # Without Blender: drawn in code and lit live, a step lower in finish
│       ├── craft-rules.md         # Binding, brand-independent rules with ids (UI-PILL-001, UI-STROKE-001, ...)
│       ├── review.md              # Fresh-eyes review: captures, independent reviewer, removal test, task walk, P0-P3
│       ├── INDEX.md               # Curated reference library lookup
│       └── mobile-app-examples/
└── production-lock/           # Gate 4: state matrix, component spec, handoff, readiness scorecard
```

Repo-only, not shipped: `TASTE.md` (Sander's taste), `design-systems/` (73 imported DESIGN.md files, Apache 2.0 and MIT, see `design-systems/NOTICE.md`), `figma-plugin/` (optional local bridge), `apps/`, `scripts/`, `private/` (gitignored team guides for private brands; never commit).

Never put a private brand's name, tokens or contract into a tracked file. Brand contracts live in their private pack repositories and reach a session through a product repository's `.sanstudio/` folder.

## Routing

Any design request routes to `design-chain`. Do not answer design questions directly and do not invoke a single gate unless the user names it.

Triggers: "design", "redesign", "mockup", "landing page", "幫我設計", "設計一個", "改一下這個 UI", a UI screenshot, a Figma link, a reference URL, or a request to critique or compare designs.

```text
request + evidence
    │
    ▼
design-chain  ── picks lane ──►  fast      G0 light → G1 → G3
                                 standard  G0 → G1 → G2 → G3
                                 major     G0 → G1 → G2 → G3 → G4
```

After every gate the chain prints the handoff block and waits for `APPROVE`, `ITERATE <note>`, `BACK G<n>` or `STOP`. Nothing else advances it.

### Skill loading rule

Read only the current gate's SKILL.md when entering it. Gate 3's `SKILL.md` is the core: read it plus the one surface file that matches what Gate 1 declared (`references/surface-web.md`, `surface-mobile-app.md` or `surface-operate.md`), never all three. Gate 3 also reads `design-md-spec.md`, `craft-rules.md`, `INDEX.md` and the matched reference `.md` files, plus the session `DESIGN.md` and the user's `TASTE.md`. Do not pre-read downstream gates; the files read ahead are the two Gate 1 needs from design-lock: `design-md-spec.md` to write `DESIGN.md` and `craft-rules.md` to write the session rules. The previous gate's output is already in the conversation.

## Two overlays on every session

- `skills/design-lock/references/craft-rules.md` is a library of floors and defaults, with ids so QA and the decision record can cite them. Floors (contrast, real content, touch targets and the other lines its opening lists) hold for every brand and scenario; an exception needs the user's words and a line in `docs/decisions.md`. Every other line is a default: Gate 1 keeps or changes it for the session's scenario (who is looking, device, distance, how long one look lasts, surroundings) and lists each change with the fact that forces it under `## Session rules` in the session `DESIGN.md`. Gate 3 and the review judge at those values. On Operate surfaces (dashboards, tools, components) its `CR-OPERATE` profile replaces the editorial spacing, type and label numbers, and a reference the user supplies outranks its style lines, each collision listed under `## Contract overrides` in the session `DESIGN.md`. Icons and other symbols read by convention keep the category's familiar pictures (`UI-ICON-002`); Gate 2's rut and first-idea rules do not apply to them.
- `TASTE.md` in the working directory is the user's. Its `## Showcase` section, when present, decides how Gate 3 presents a finished capture (Sander's asks for an abstract backdrop); the backdrop never enters the mockup. In this repo it is Sander's. Buyers get `skills/design-chain/assets/TASTE.template.md` and copy it to their project. Session `DESIGN.md` overrides taste tokens; craft floors override both.

## Output

Artifacts never go into `skills/`. Output root is `$SANSTUDIO_OUTPUT`, else `./sanstudio-output/`:

```text
<output-root>/
  latest -> sessions/<timestamp>-<slug>
  sessions/<timestamp>-<slug>/
    DESIGN.md
    research/report.md
    html/            # G3 mockups, html/directions/ for G2 wireframes
    docs/            # decisions.md, G4 package
```

Every visual artifact is an HTML file on disk, never inline. Images are mandatory in hi-fi; CSS-only is the recorded fallback.

## Figma

sanstudio does not use Figma. Gates read screenshots and URLs and write HTML, `DESIGN.md`, captures and Markdown; a Figma link given as a reference is answered with a request for screenshots. `figma-plugin/` is a v2 leftover (local bridge plus `schema-v0.2.md`); nothing in `skills/` uses it.

## Handoff blocks

`---RESEARCH-LOCK---`, `---CONTEXT-LOCK---` (and `-EVALUATED-`), `---DIRECTION-LOCK---`, `---DESIGN-LOCK---`, `---PRODUCTION-LOCK---`, each with a `-PARTIAL-` form on STOP.

## Retreat

`BACK G<n>` from any gate. Downstream artifacts are marked stale in `docs/decisions.md`. Lanes upgrade after G0 or G1 only, never downgrade silently.

## Packaging for Agensi

`./scripts/package-agensi.sh` builds `dist/sanstudio-pack-v<version>.zip`, one skill pack sold as one listing, from an allowlist plus `packaging/agensi/` (pack README, NOTICE, listing draft). It fails on private identifiers, local paths, scripts or binaries, images, symlinks, Agensi's security-scan patterns, unresolved cross references, frontmatter problems and the delivery limits (200 non-SKILL files, 6,000,000 characters). Run it before every listing update.

## Working rules

- No em or en dashes in user-facing copy. No trailing punctuation in titles.
- Match the user's language. Design terms stay in English.
- Reference library: drop screenshots into `mobile-app-examples/<industry>/`, annotate with `_template.md`, update `INDEX.md`. Screenshots stay out of the package; annotations ship.
