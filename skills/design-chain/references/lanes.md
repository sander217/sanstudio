# Lanes

A lane is the depth of the chain. It decides which gates run and how heavy G0 is. The user can set it with `lane: fast|standard|major`. Otherwise classify from the request.

## Signals

| Signal in the request or evidence | Lane |
|---|---|
| "tweak", "adjust", "polish", "make X bigger", one component of an existing screen or contract, ITERATE on a previous session | fast |
| "redesign", "new screen", "new flow", "landing page", "onboarding", a screenshot plus "improve this", one component of a product with no screens or visual authority yet, a set of separate pieces of one kind ("eight sidebars", "ten buttons", an icon set) | standard |
| "new app", "design system", "whole product", "for the engineers", "production", "handoff", three or more screens of one product named | major |

A set of separate pieces is one component shown several ways, however many there are, for one product or for several: each stands alone and nobody moves from one to the next. It is major only when the request asks for a handoff or says engineers will build from it.

When signals conflict, pick the heavier lane and say why in one line.

Invention scope (`modes.md`) bounds the lane: `extend` fits the fast lane and never runs G2; `world` scope (a new visual world, a redesign or rebrand) needs at least standard.

## What each lane runs

### fast

1. G0 research, light: Evaluate mode on the request. Two to five findings and an explicit list of unknowns. With a search tool, one short desk pass: the product's own page when the product is real, and one search on the thing being changed, each source recorded with its URL.
2. G1 context lock: ITERATE or CONSTRAINED entry. Inherit `DESIGN.md` from the prior session when it exists; otherwise extract from the screenshot.
3. G3 design lock: one direction. Before and after diff. Anti-Slop Pass, Hi-Fi Fill Checklist, `DESIGN.md` lint and the fresh-eyes review still run.

No G2. The fast lane does not explore alternatives; if G0 or G1 shows the approach itself is open, upgrade to standard.

### standard

1. G0 research, full: Explore or Evaluate as fits. With a search tool, desk research runs by default, for a real product and an invented one: the product's own public pages first, then comparable products, then the domain facts the design rests on, each source recorded with its URL.
2. G1 context lock: full inference, `DESIGN.md` emitted, surface declared.
3. G2 direction lock: three directions, each tied to a finding, at least one standing on named references and at least one the model's own (exceptions in direction-lock Step 3), one recommended.
4. G3 design lock: the selected or combined direction, hi-fi, QA, review.

### major

Standard plus:

5. G4 production lock: state matrix, screen inventory, responsive matrix, component spec, final copy, interaction and accessibility spec, dev handoff, an independent review of the states it adds, readiness scorecard.

## Upgrades

Upgrade only at these points, and only upward:

- After G0: research shows the problem is broader than the request.
- After G1: the surface or flow count exceeds what the lane covers.

After G2 has started, do not upgrade; finish the lane and offer G4 as a follow-up. Announce every upgrade:

```
LANE UPGRADE fast -> standard
  reason: <one line citing the finding or context field>
```
