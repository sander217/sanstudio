---
version: alpha
name: My Brand Taste
description: |
  Your brand's taste, loaded by Gate 3 as defaults. Copy this file to TASTE.md
  in your project root and edit. The session DESIGN.md overrides any token here.
  Craft floors (skills/design-lock/references/craft-rules.md) always apply on top.
  Gate 1 may change a line here for a scenario fact and lists it under
  "Session rules" in the session DESIGN.md for you to correct.
colors:
  # Neutral surfaces. Avoid pure #000; pure #fff only as a light surface,
  # never as text.
  surface: "#FAFAF7"
  surface-dark: "#1A1C1E"
  on-surface: "#1A1C1E"
  on-surface-dark: "#F4F4F2"
  # Leave primary and accent empty to let each project choose. Fill them to
  # pin a brand color across every project.
  # primary: "#1F3A5F"
  # accent: "#C8553D"
typography:
  # heading: "Clash Display"
  # body: "Switzer"
---

# Taste

> Partial DESIGN.md. Gate 3 loads it after the craft rules. Everything here is a
> default you own; the session DESIGN.md wins when it specifies a value.

## Overview

Write three to five sentences on how your product should feel. Name the
reference world (editorial, utilitarian, playful, luxury) and what you reject.

## Colors

How many colors per screen, which family the primary comes from, what the
accent is allowed to do. Semantic colors (success, danger) are not counted
against the limit but still restrained.

## Typography

Scale steps, weights used for hierarchy, any pairing rule. Name your display
and body faces here and say in one line why they fit your brand. Craft rule
`CR-TYPE-002` accepts any face, Inter included, as long as it was chosen from
the brief and style rather than defaulted.

- Display:
- Body:
- Figures / code (optional, one role only):

## Gradient

Leave this section out and no gradient will be used. To allow one, declare
a recipe. Craft rule `CR-COLOR-005` enforces one hue family, three stops at
most, lightness-driven, readable ink at the lightest stop, never on text or
inside chips.

```yaml
gradient:
  name:
  hue:            # OKLCH hue range, e.g. 258-262
  stops:
    - { name: dark,  hex: "" }
    - { name: mid,   hex: "" }
    - { name: light, hex: "" }
  direction:      # e.g. 160deg
  ink-on-top:     # the text color that must pass contrast at the lightest stop
  allowed-on:     # hero field, one section band, primary CTA
  never-on:       # text, chips, inputs, body copy backgrounds
```

## Layout

Density, white space, default composition (single column, asymmetric, grid),
and what you consider a web pattern that must not appear in an app. Craft
rules `CR-SPACE-001`, `CR-SPACE-002`, `CR-SPACE-003` and `UI-TAB-001`
already guarantee gutters, text insets that grow with the type and padded
tab labels; write here only if your brand
wants more room than that.

Spacing numbers here apply to pages people read (landing pages, marketing
sites, docs). Work surfaces (dashboards, tools, admin, and components such as
a sidebar or a table) follow the craft profile `CR-OPERATE` instead; to set
your own numbers for them, write them under `## Operate` below.

## Operate

Optional. Your preferences for product interfaces: the ground (white or a
cool grey), row height, type steps, how group labels look, how the active item
is shown, which color is spent on signal. Leave it out and the `CR-OPERATE`
craft profile decides.

## Showcase

Optional. How a finished capture is shown to you: plain, or on a backdrop
(an abstract image, soft color fields from the palette), and what stays
plain (a sheet comparing several outputs). Leave it out and captures are
shown plain. The backdrop is presentation and never enters the mockup.

## Elevation & Depth

Shadows or none, how containers separate (surface difference, hairline, space).
A shadow limit here is for solid surfaces; glass panels follow the recipe in
`panel-styles.md`.

## Shapes

The tone your corners should carry (precise, neutral, soft, expressive; see
`CR-RADIUS-001`), pill usage, icon style (outline or filled, stroke width),
and the panel style you prefer: Glass, Expressive, Precision Dark or solid for
consoles and dashboards, Physical for screens that can be a real situation.

## Components

Component-level preferences: button hierarchy, chip policy, list row anatomy.

## Do's and Don'ts

Write them as lint rules. One line each. These are added to the session's
binding rules.

### Do

- Do use real content in every mockup: real names, amounts and dates.
- Do keep one focal point per screen.

### Don't

- Don't use more than three colors on one screen.
- Don't use a web hero section inside a phone frame.

## Dislikes

Free-form list. Gate 3 scans it before the final checklist.

- Example: rainbow chips used as information.
- Example: every card with a drop shadow.
