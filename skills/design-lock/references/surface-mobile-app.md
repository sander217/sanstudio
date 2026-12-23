# Gate 3 surface file: mobile app

Read this with `skills/design-lock/SKILL.md` (the core) when Gate 1 declared
`product_surface: mobile-app`. Read `skills/design-lock/mobile-app-patterns.md`
too, before any app HTML: it holds the components, the CSS and the phone
frame. Every section names the core step it belongs to, and step numbers are
the core's. Rules stated in the core are not repeated here.

The lines here are defaults for a phone app used the usual way. Where
`## Session rules` in the session `DESIGN.md` changed one for the scenario (no
tab bar, a larger target, the main action placed elsewhere), the session
answer holds, including over a line marked mandatory.

When the app's visitor mode is Operate, read
`skills/design-lock/references/surface-operate.md` as well.

---

## Hard layout constraints: app rules (core, top of file)

### ⛔ APP-SPECIFIC LAYOUT CONSTRAINTS (when surface = mobile-app)

These REPLACE rules 1-4 and 6 (rule 2 is in the core; rules 1, 3, 4 and 6 are web rules this run does not load). Rules 5 and 7 still apply.

A1. **Screen = one purpose.** Each screen does ONE thing. No scrollable
    multi-section landing pages inside an app.

A2. **Navigation bar + content + tab bar.** This is the anatomy.
    Nav bar: 44pt (iOS) / 64dp (Android). Tab bar: 49pt+34pt safe area (iOS) /
    80dp (Android). Content fills the middle.

A3. **Safe areas are sacred.** Status bar: 59pt (iPhone Dynamic Island) /
    47pt (notch) / 24dp (Android). Home indicator: 34pt (iOS) /
    48dp (Android gesture nav). NEVER place interactive elements in these zones.

A4. **Thumb zone drives action placement.** Primary actions in bottom 1/3
    of screen. Secondary in middle. Destructive/rare actions in top or behind menu.

A5. **Touch targets ≥ 44x44pt (iOS) / 48x48dp (Android).** No exceptions.
    Spacing between targets ≥ 8pt.

A6. **No website patterns in apps:**
    - No hero sections or section-gap rhythm (wide section gaps = web)
    - No full-bleed marketing bands or editorial banding
    - No 50/50 or 60/40 splits (use full-width stacked)
    - No sticky sidebar, no breadcrumbs

A7. **Phone frame is mandatory.** Every app mockup wraps in a CSS phone frame
    with status bar, dynamic island/notch, and home indicator.
    See `mobile-app-patterns.md` Section 6.

**Self-check after generating HTML (APP):**
- Does it look like a real installed app, not a website in a phone frame?
- Is there ONE clear action per screen?
- Are primary actions in the bottom third (thumb zone)?
- Can you identify the platform (iOS/Android) from the nav style alone?
- Is the tab bar ≤ 5 items?

---

## Surface-Fit lines (core Step 0)

- **Mobile app (iOS):**
  - Must use: navigation bar (44pt), tab bar (49pt), safe area insets
  - Must NOT use: web hero, editorial banding, sidebar, floating cards
  - Typography: -apple-system / SF Pro, 17pt body, 34pt large title
  - Navigation: push/pop stack within tabs, modal for creation flows
  - Read `skills/design-lock/mobile-app-patterns.md` for components and CSS
- **Mobile app (Android):**
  - Must use: top app bar (64dp), bottom navigation (80dp), edge-to-edge
  - Must NOT use: iOS chevron back, centered nav titles
  - Typography: Roboto / system-ui, 16sp body, 28sp headline
  - Navigation: bottom nav (3-5), drawer for 6+, FAB for primary create action
  - Read `skills/design-lock/mobile-app-patterns.md` for components and CSS
- **Mobile app (cross-platform / unspecified):** default to iOS visual language

---

## Reference Lookup: procedure (core Step 3)

### Load order

1. Read `skills/design-lock/references/craft-rules.md` and the user's `TASTE.md`
   (defaults plus their Do's and Don'ts). Floors are hard constraints on par with the
   visual contract. Every other rule id, and every line in this file, holds unless
   `## Session rules` in the session `DESIGN.md` changed it for the scenario.
2. Read `skills/design-lock/references/INDEX.md` — find the 2–3 most relevant entries
   by matching (in priority order):
   - `industry` (from CONTEXT-LOCK)
   - `style_tags` (compatible with visual_contract + taste)
   - `components` (from direction + screens planned)
3. For each matched entry, open its `.md` file (under `mobile-app-examples/<industry>/`):
   - The **"為什麼這是 hi-fi"** section = what to replicate visually
   - The **"我的處方"** section = binding decision rules for this generation
   - The **"可直接複用的 component"** = structural inventory to mirror
   - The screenshot itself (`.png`) may be viewable via Read tool if needed

### Announce (mandatory before generating HTML)

```
📚 REFERENCE MATCH
Matched [N] references for this generation:
1. [001-cashapp-home]: industry match, dark-neon style match
2. [005-monarch-transactions]: component match (transaction-row, category-pill)
3. [011-copilot-categories]: layout pattern match

Craft rules loaded: [N] from craft-rules.md
Taste rules loaded: [N] from TASTE.md | template defaults
Top 3 prescriptive rules from matched references:
- [quoted rule 1]
- [quoted rule 2]
- [quoted rule 3]
```

### Embed trace comments in HTML

During generation, embed reference attribution so iteration can verify compliance:

```html
<!-- REF: 001-cashapp-home — balance card anatomy -->
<section class="balance-card">...</section>

<!-- REF: 005-monarch-transactions — transaction row -->
<article class="transaction-row">...</article>

<!-- MANIFESTO: rule 3 (data viz mandatory) — sparkline added here -->
<svg class="sparkline">...</svg>
```

These comments are for self-audit and review, not for production. Keep them.

### Fallback when INDEX is empty

If `INDEX.md` has no populated entries for the target industry/style, state explicitly:

```
⚠️ No curated references matched for [industry] + [style].
   Falling back to convention-based hi-fi.
   Risk: output may tend toward generic "mobile app" default.
   Recommendation: add 3–5 references for this industry before next iteration.
```

Then proceed with the conventional `image_search` + pattern-file approach —
but be extra strict on the Hi-Fi Fill Checklist (Step 12) to compensate.

---

## Viewport: devices (core Step 6)

### Mobile App
| Device | Size | Use as default |
|---|---|---|
| iPhone SE | 375 x 667pt | Legacy/compact |
| iPhone 15 | 393 x 852pt | ✅ iOS default |
| iPhone 15 Pro Max | 430 x 932pt | Large variant |
| Android compact | 360 x 800dp | ✅ Android default |
| Android medium | 412 x 915dp | Common midrange |

Default: iPhone 15 (393pt) unless user specifies platform or device.
Always state safe area values in the declaration.

---

## Images and icons (core Steps 8 and 9)

App screens source photos by the methods under "Image Strategy" in
`skills/design-lock/references/surface-web.md` (image search first, then a photo
that is free to use, then CSS only), at the app sizes and formats in
`mobile-app-patterns.md` §9. App icon sets are in §8 of the same file.

---

## Hi-Fi Mockup Generation: app parts (core Step 10)

### HTML Technical Requirements (Mobile App)

```
- Single self-contained HTML
- Wrap in CSS phone frame (see mobile-app-patterns.md §6)
- Status bar with time (9:41) + signal/wifi/battery icons
- Dynamic Island or notch cutout (iOS) via CSS
- Safe area insets via env(safe-area-inset-*) or hardcoded pt values
- Tab bar with Iconify icons (lucide for iOS, mdi for Android)
- Navigation bar with back button, title, optional right action
- Content area with overscroll-behavior: contain
- Touch states: a pressed look set on pointerdown (`CR-MOTION-006`), :active as the fallback. No :hover, no cursor:pointer
- System font stack: -apple-system, BlinkMacSystemFont, Roboto, sans-serif
- Images via image_search or a photo that is free to use (no gray placeholders)
- Dark mode: #1C1C1E (iOS) or #121212 (Android), never pure #000
- Reference trace comments embedded (<!-- REF: ... --> — see Step 3)
- DESIGN.md token comments embedded — when using a tokenized value, annotate:
  e.g. `<button style="background:#3DD68C">` becomes
       `<button style="background:#3DD68C"><!-- {components.button-primary.backgroundColor} --></button>`
  This lets review verify which tokens were actually used.
```

**App Layout Decision Table** (when surface = mobile-app):

| Content type | Use this | NOT this |
|---|---|---|
| List of items | Full-width rows (44pt+ each) | Card grid |
| Item detail | Scrollable single column, sticky bottom CTA | Split pane |
| Settings | Grouped table view (iOS) / preference list (Android) | Free-form cards |
| Creation flow | Modal + step progression | Inline form on existing screen |
| Media gallery | Grid (2-3 columns), tap-to-expand | Carousel only |
| Chat/messages | Reverse scroll, input pinned to bottom | Top-aligned input |

### Screen Flow Rhythm — Mobile App (multi-screen)

App screens are NOT sections on a long page. Each screen is discrete:

```
Tab 1 (Home):    feed/list → item detail → action → confirmation
Tab 2 (Search):  search bar + results → filter sheet → detail
Tab 3 (Create):  modal → step 1 → step 2 → done (dismiss modal)
Tab 4 (Activity): notification list → item detail
Tab 5 (Profile): settings list → sub-settings → account management
```

Design screens in the order a user encounters them (core loop first).

---

## QA: app lines (core Step 17)

Run these lines with the core QA checklist.

```
- Layout (app): phone frame present, safe areas clear, tab bar ≤5 items,
  one purpose per screen, no web hero/section patterns
- Touch targets (app): all ≥ 44x44pt, spacing ≥ 8pt between targets
- Navigation (app): back button on non-root, tab bar highlights correct tab,
  swipe-back doesn't conflict with horizontal scroll
- Platform fidelity (app): iOS looks iOS, Android looks Android, no mixing
- Interaction (app): :active press states only, no :hover, no cursor:pointer
```

---

## Anti-Patterns: app entries (core, end of file)

These continue the core list under their original numbers.

13. **Web layout in app shell:** Hero section + scrolling sections inside a tab = not an app.
14. **Mixed platform language:** iOS back chevron + Android FAB + web hamburger = Frankenstein.
15. **Tiny touch targets:** Anything < 44x44pt is a usability failure. Common with icon-only buttons.
16. **Ignoring safe areas:** Content behind status bar or home indicator.
17. **Tab bar overflow:** More than 5 items in bottom nav. Use drawer instead.
18. **Hover states in app:** Apps don't have hover. Use :active press states.
19. **Desktop nav in app:** Sidebar nav, breadcrumbs, top horizontal nav bar inside a phone frame.
