# Gate 3 surface file: Operate work surfaces

Read this with `skills/design-lock/SKILL.md` (the core) when Gate 1 declared
a work surface: `visitor_mode: operate`, or a dashboard, a tool, an admin
screen or a desktop app, or a single component such as a sidebar. A mobile
app in Operate mode reads it together with the mobile app surface file.
Every section names the core step it belongs to, and step numbers are the
core's.

Most of what Operate needs is in the core and is not repeated here: the note
that a work surface often has no image slots (Step 8), the inline SVG icon
path for a self-contained file (Step 9), the `CR-OPERATE` lines of the
Anti-Slop Pass (Step 11), and the layout line with its Operate clause and
the mode duty line of the QA checklist (Step 17).

The hard layout rules are cited below by number. Rules 2, 5 and 7 are in the
core. The others, rule 8 included, are in the web surface file, which this
run does not open: the paragraph below says all a work surface needs from
them.

---

## Hard layout constraints: the Operate reading (core, top of file)

### ⛔ OPERATE LAYOUT CONSTRAINTS (dashboards, tools, admin, and components such as a sidebar)

Rules 1, 3, 4, 6, 9 and 10 (web surface file) are for pages people scroll and read; they
do not apply to a work surface. Rules 2, 5 and 7 still apply. Rule 8 bans the
eyebrow above a heading; a tracked group label over rows is allowed
(`CR-OPERATE-004`). Density, type steps and figures follow the `CR-OPERATE`
lines in `craft-rules.md`, at the session's values where `## Session rules`
changed them. When the job is a single component, render the
component in place at its real size. The rest of the screen is quieter than
the component and is this product's own content, enough to show the component
at work; a generic table standing in for it is a miss.

**Panels and corners.** When `## Shapes` in the session `DESIGN.md` names a
panel style (Glass, Expressive or Precision Dark), read
`skills/design-lock/references/panel-styles.md` before Step 2 and build to
its recipe. A control console with a map, camera or photo behind it and
opaque panels on top is a miss: say why in `docs/decisions.md` or use Glass.
A screen watched for hours is the exception and takes Precision Dark. When it
names Physical, read `skills/design-lock/references/physical.md` instead.
Corners follow the scale in `## Shapes` (`CR-RADIUS-001`).

---

## Hi-Fi Fill variants (core Step 12)

Where a line of the core Hi-Fi Fill Checklist says "Operate: variant in its
surface file", the matching line here replaces it. The wording is the
original; only its place changed.

- **Illustration, color block or gradient section.** On Operate: one data
  module built from the product's own data instead; a restrained posture is
  not a failure.
- **Category / tag color coding.** On Operate a status is a figure, a word or
  one count badge.
- **Typography hierarchy levels.** Operate: 20 / 14 / 12 / 11, or the sizes
  `## Session rules` sets.
- **Brand accent in ≥3 places.** On Operate the accent is spent on signal,
  CR-COLOR-004, and one declared shell surface, a rail or a header, may carry
  it too; count it as passed when every other use has a signal role. Inside a
  host: n/a (`CR-HOST-001`).
- **Avatars.** Operate: neutral-tone initials.
