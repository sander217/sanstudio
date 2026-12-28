# Fresh-eyes review

The agent that built a mockup is the worst judge of it: it remembers what it
meant, not what it made. Gate 3 ends with a review done from the rendered
result by a context that did not build it. The same protocol runs for a
CRITIQUE request on an existing design and for `REVIEW` on demand.

## When

- Gate 3, after the Anti-Slop Pass and Hi-Fi Fill, before the user sees the
  mockup. Every lane. On the fast lane the removal test and the task walk
  cover what the change touches, not the rest of the screen.
- Gate 4, for the states it added, under the scope and rounds it sets there.
- Gate 1, when the entry type is CRITIQUE: the review is the critique.
- On demand: the user replies `REVIEW` at any gate that has a rendered artifact.

## 1. Render and capture

Open the HTML in whatever browser tool the agent has and capture the surface
at the sizes it ships at:

- Web: 1440 wide full page, and 390 wide full page. A desktop-only work
  surface or component (Operate, no mobile entry in the brief) skips the 390
  capture and says so. Headless Chrome will not size its window below about
  500px: for a 390 capture, load the page in a 390px wide `iframe` inside a
  wrapper page and capture the wrapper.
- Mobile app: the declared device at its point size (393 x 852 by default),
  each key screen.
- The user's own viewport, when the host reports it.
- An icon set: one more capture with every label hidden, at the smallest
  size the icons ship at, for the recognition test in the craft verdict.
- Every interactive state the brief names (open menu, error, empty), driven,
  not imagined. Headless capture cannot click, so build each such state
  behind a hash or a class (`#state=menu`, `?site=all`) and load the page
  straight into it for its capture. The hash calls the same handler the
  user's click calls; a hash that paints the end state directly hides
  behaviour bugs.

Settle or disable entrance motion before capturing; an element hidden by
animation timing reads as missing. Headless virtual time can also freeze
a CSS transition half way, so a selected state looks unselected: add
`--force-prefers-reduced-motion` to the command or switch transitions off for
the capture. Then open each capture once and check that it really shows the screen and state its filename says: no blank or black region, the right screen, fonts
loaded, images loaded. An invalid capture is recaptured, never reviewed.

No browser tool, or the one you were told to use does not answer, but a local
Chrome, Chromium or Edge binary: capture in headless mode. Give each capture a fresh profile in a temporary directory and
read the file back to check it rendered:

```
"<chrome binary>" --headless=new --hide-scrollbars --no-first-run \
  --user-data-dir="<temp dir>" --window-size=1440,900 \
  --force-device-scale-factor=2 --virtual-time-budget=4000 \
  --screenshot="<session>/review/<name>.png" "file://<absolute path to html>"
```

On macOS the binary is usually
`/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`; elsewhere try
`google-chrome`, `chromium` or `msedge` on the path. This captures the page at
rest only; states the brief names need a class that forces them in the HTML.

No such binary either: any engine already on the machine will do, such as the
system's own web view or a browser a test tool brought along. Try before you
give up. A rule about which browser to use for the web does not cover drawing
your own local file; a rule against starting other programs does, and then
there is no render.

Nothing rendered: review from source and record `evidence gap: no render`
with what you tried and how each try failed. The best disposition is then
`fix, no render`, and the craft verdict is `not judged`. The independent
reviewer still runs: a fresh reader of the source sees more than the builder.

## 2. Keep it independent

When the agent has a subagent tool, spawning the reviewer is required, for a
single component as much as for a page; cost and size are not reasons to skip
it. Spawn it with only:

- the request, the CONTEXT-LOCK summary and the direction contract;
- the paths to `craft-rules.md`, the surface file Gate 3 loaded, the taste
  file, any `.sanstudio/` contract, `modes.md` and `refine.md`;
- the session `DESIGN.md`, for the contract and its `## Session rules`;
- `docs/decisions.md`, so a recorded departure from the contract is not
  reported as drift;
- the HTML path and the capture paths; when Gate 3 built more than one
  direction, all of them in the same review, each with its `Stands on` line
  from the Gate 2 card, and a line saying so when they are on the component
  axis or are convention work;
- the `references` from the research lock, `existing_identity` from the
  CONTEXT-LOCK block and `brand_colour` from the DIRECTION-LOCK block;
- the reference captures, when Gate 1 extracted a reference;
- any limit the user set on the run, such as the only folder it may write in;
- the output contract below.

Do not pass your reasoning, your self-assessment or the QA results; they anchor
judgment. Only without a subagent tool, finish the build first, then run the
review as a separate pass and lead the report with:

```
DEGRADED: single-context review (<reason>)
```

A silent single-context review is a failed review, and a degraded one never
gives `ship`. On two test builds the builder's own pass found no P1; a fresh
reviewer then found four on one and three on the other. The best it can end on
is `fix, no independent review`, once its own fixes are in. The user hears it
first. Their `APPROVE` accepts it, and `REVIEW` in a new conversation gives
the mockup the fresh eyes it lacked.

## 3. What the reviewer returns

**Specificity verdict.** Was this made for this product? Put a competitor's
name on it and answer in one word: `own` when something on the screen turns
false, and say what; `swappable` when nothing does. Leave out the frame that
the category or a host fixes. In a set, one word per piece. `swappable` is a
P1. When the build dropped what the locked card promised, it is fixed here.
When the build kept it, the card itself was the cause, and it is carried to
the user as `BACK G2`. Do not ask it when no direction was locked (the fast lane), on convention work, or of a
direction that is the category's usual answer on purpose (the Baseline, the
familiar version). Name the `CR-WORLD-001` cluster if it landed in one.

When the CONTEXT-LOCK block carries `invented_subject`, judge the subject
too: one of the three this kind of screen is always shown with, or in a set
two main regions of the same kind, is a P1. In a set the later piece is
rebuilt with another subject. On a single screen it is carried to the user as `BACK G1` (Disposition, below).
When the set was asked for as different designs, judge it as a whole too:
write down what fills each piece, leaving out the frame its category fixes (a
sidebar's name on top, its account at the bottom). When the locked direction
filled most of them the same way (grouped rows with a figure at the end),
colour and content do not make them different designs. That is one P1 for the
set, carried to the user as `BACK G2`. When the card planned them apart and
the build did not, it is an ordinary P1, fixed here.

**Removal test.** Everything on the screen has a job. On each screen take at
least five things, the least needed looking first, among them one picture,
one control and one gap (no picture on the screen: say so and take another
thing). Look first for what says a thing twice: an icon beside its own word
on a lone button, the same mark on every row, a line another part already
gives. Some repeats do have a job and stay: the different icons down a
navigation list or along a toolbar (people find the place by shape), the mark
that explains the same mark elsewhere in the product, a part that holds still
while the screen changes state, the screen's own title and the product's own
logo. Write one line for each: what does the person lose without it?

- A loss in the person's own terms, something they could no longer see,
  decide or do, keeps it.
- "Balance", "it fills the space", "it feels premium", or a thing another
  part of the screen already says, is no loss: take it off, or give it the
  job.
- For a picture, name the sentence it proves (`CR-CONTENT-009`).
- For a control, use it, or read its handler in the HTML when you cannot.
  Try the printed shortcuts too. Drawn and dead is a P1 (`CR-FINISH-003`).
- For a gap, name the relation it shows, then find the same relation
  elsewhere on the screen: a different gap there fails `CR-LAYOUT-006`.

End each line with exactly one verb: `keep`, `remove`, or `give it the job`
with the job named. The verb alone decides whether it is done, never a
severity tag. A defect in a thing worth keeping goes under the priority
issues, and its line still says `keep`. When a thing has no job but has to stay for now (copy only
the owner can cut, something the request or the direction contract names),
write `keep` and that reason. A thing you find useless anywhere else in the
review gets its line here too, not a priority tag.

When every line on a screen says `keep`, add one more for that screen:
`weakest`, the thing it would miss least, and what the person would get wrong
or fail to do without it. If you cannot finish that sentence, or another part
of the screen already gives the answer, the verb is `remove`. It may be a
thing already listed; this line's verb then wins. There is no number to
reach: `keep` stands once the loss is real.

The test asks for purpose, not for less. A large or unusual drawing that
carries the decision has the strongest job on the screen, and cutting it to
look calmer is the failure. Return the lines themselves: "passed" without
them is a test that was not run.

**Promise check.** Each direction-contract block (IDEA, LOOK, JOURNEY, FIRST SCREEN, SIGNATURE MOVE, DONE WHEN): kept, partly kept or broken,
with the evidence on the capture. Skip on `extend` scope.

**Directions side by side.** When more than one direction was built, answer
for each pair: are these two different layouts? List each first screen's
regions in reading order. The same list with other words, colours or card
contents is one direction built twice: a P1 on the page that was to be the
model's own (the later-built page when neither or both were). It is not
fixed inside Gate 3: it is carried to the user with both lists as `BACK G2`,
where a replacement gets its card and the user's pick. For a
direction marked own, also answer whether it could be reached from a named
reference by changing words and colour. If it could, that is a P1. Skip this
paragraph on the component axis and on convention work, where Gate 2 keeps
one structure on purpose.

**Identity kept.** On a redesign of an existing product: the name is
unchanged, the logo is the product's own file and not a redrawing, and the
brand colour is kept or changed exactly as `brand_colour` in the
DIRECTION-LOCK block says (no block means kept), or as a line in
`docs/decisions.md` that carries the user's own words says (a BASELINE
sign-off, a pick made after more than one direction was built). A redrawn
logo, a changed name or a colour change neither of them carries is a P1.

**Mode check.** The first-viewport duty and self-check for the visitor mode
(`skills/design-chain/references/modes.md`). For Persuade, the recall test: what could someone describe the next day after seeing only the first screen?

**Session rules.** Read `## Session rules` in the session `DESIGN.md` before
judging anything else. A changed rule is judged at its session answer; floors
and every unlisted rule are judged as written. The changes are judged too:
does the scenario fact force the change, and does the result still serve the
rule's intent? A change with no scenario fact, a floor that was changed, or a
change that only makes the screen more ordinary is a P1. Then make the check
no fixed rule can: read the capture the way the scenario says it is read (at
that distance, for that long, with that input) and say whether the one
question is answered. A surface read from far away gets one more capture,
scaled to its apparent size at that distance. Check that the states the
`Unattended` and `A slip costs` lines name were designed.

**Craft verdict.** The task walk below asks whether the screen works, not how
finished it is: one can pass every step and still look like a template. Judge
finish on its own, from the captures:

- Put the capture beside the best product in its category you can name (and
  beside the reference captures, when there are any) at the same scale. Could
  a working designer tell within two seconds which one the model made? If so,
  list what gives it away: type scale, row rhythm, alignment, tonal steps,
  depth, density, how real the content is. Each item is a P1.
- On Operate, check the profile was used: rows, insets, type steps and group
  labels as `CR-OPERATE` or the session rules set them, not editorial spacing
  on a work surface.
- Check the corners against the tone in `## Shapes` (`CR-RADIUS-001`): size
  steps, nesting, and whether type and corners speak the same language. When
  a panel style is named, run "Check on the render" in
  `skills/design-lock/references/panel-styles.md`, or in
  `skills/design-lock/references/physical.md` for Physical. A miss is a P1.
- When a reference was supplied, check `CR-FINISH-003` against it: its
  modules, content and actions must not reappear. A copied module is a P1.
- When the CONTEXT-LOCK block names a `host`, ask two things of the capture:
  could the interface pass as the host's own, and is the thing being worked
  on the richest part of the screen? A main colour of the app's own, or an
  object drained to outlines or grey, is a P1 (`CR-HOST-001`, `CR-HOST-002`).
- On Operate, read every meter, sparkline or timeline drawn inside a row
  (`CR-OPERATE-006`). Say what it shows and compare two rows without a
  legend. One you cannot read is a P1: redraw it or keep only the number.
- On an icon set, or any symbol read by convention, run the recognition
  test (`UI-ICON-002`) on the unlabelled capture: write the name you would
  give each icon before looking at its label. An icon you cannot name, for
  a concept the category already has a picture for, is a P1. An icon for a
  concept with no established picture passes only where its label is shown
  beside it.

Report the verdict as `holds` or `gives away`, with the list.

**Task walk.** Name the two or three tasks this surface exists for, or one
task per piece in a set of separate pieces, and give each to the persona below
most likely to fail it. On Persuade and Experience one of them is saying, from
the first screen alone, what is offered and to whom. When the CONTEXT-LOCK
block names a `host`, one is putting right something the assistant got wrong:
seeing what changed and why, and taking it back, with nothing moved that
nobody asked for.

Break each task into its steps and do them on the page; when you cannot drive
it, read the handlers and say so. Type the way a person does, key by key, and
make one slip on the way: a script that sets a whole value at once misses what
happens in between. Rate each step for that persona:

| Rating | The step |
|---|---|
| 1 | done without trouble |
| 2 | done, with effort: a guess, a second look, something to remember |
| 3 | some of these people get it wrong or give up here |

A 3 is a P1, or a P0 when nobody gets past it. A 2 with a clear fix is a P2.
Report each task by its worst step, by name. Never add steps up or average
them: one step that loses people is not made good by five easy ones. A verdict
pass walks each repaired step again.

On the way, look through Nielsen's ten heuristics for what the steps do not
show: status in sight, the person's own words, a way back, consistency, errors
prevented, nothing to remember, a quick way for regulars, nothing competing
for attention, errors that say how to recover, and first use (with nothing
explained, does a newcomer know what each control does and what unit each
figure is in?). They are a list of places to look, not a scale. Give no score;
what you find goes to the priority issues.

| Persona | Who | Picks up |
|---|---|---|
| Mina | expert on a deadline, keyboard first | missing shortcuts, extra clicks, forced tours |
| Theo | first visit, no context | jargon, icon-only controls, unclear next step |
| Ana | screen reader and keyboard only | focus order, labels, contrast, motion |
| Kai | breaks things on purpose | long input, empty and error states, double submit |
| Lu | one thumb, on a train, interrupted | touch targets, reachability, lost progress |

| Surface | Personas |
|---|---|
| Landing, marketing | Theo, Kai, Lu |
| Dashboard, admin, tools | Mina, Ana |
| Checkout, booking | Lu, Kai, Theo |
| Onboarding | Theo, Lu |
| Forms, wizards | Theo, Ana, Lu |
| Docs, reading | Theo, Ana |
| App inside a host | Theo, Lu |

When `.sanstudio/PRODUCT.md` or a contract names real audiences, add one
project persona built from them.

**Priority issues.** Three to five, or as many as there are P0 and P1, most
impactful first, each tagged:

| Tag | Meaning | Action |
|---|---|---|
| P0 | blocks the task | fix before the user sees it; still open after the last round, it is the first thing they hear |
| P1 | significant difficulty; a user would contact support | fix before the user sees it; the ways out are under Disposition |
| P2 | annoyance with a workaround | backlog |
| P3 | polish | backlog |

Each issue: what, why it matters, the concrete fix, and the refine verb that
addresses it (`skills/design-chain/references/refine.md`).

**Craft.** Rule ids from `craft-rules.md` that fail, and `.sanstudio/qa-policy.yml`
gates that fail.

**Disposition.** Exactly one of four words: `ship`, `fix`, `rebuild` or
`recapture`. `pass` and `accept` are not among them. A visual surface ships
only when it was rendered, a context that did not build it reviewed it, the
craft verdict `holds`, no P0 is open, no P1 blocks it, and no removal test
line still waits on `remove` or `give it the job`.

A P1 blocks `ship` until one of three things is true:

1. It is fixed.
2. The user has accepted it in their own words, in `docs/decisions.md`.
3. It is carried to the user, because an earlier gate made it and Gate 3 cannot
   undo it. There are four of these and no others: the subject of a single
   screen is one of the usual three (`BACK G1`); the locked card was
   built as promised and is still `swappable` (`BACK G2`); a direction that was built
   is the same as another, or is not the model's own though it says so
   (`BACK G2`); the locked direction gave a set of different designs one
   skeleton (`BACK G2`). The disposition covers the rest and says so in the
   same breath: `ship, 1 P1 to the user`, or `fix, 1 P1 to the user` when
   another P1 is open too.

Any other P1 keeps the disposition at `fix`, however good the reason it was
not fixed. "Declared backlog", "known limit" and "no source for it" are
reasons, not a fourth way. Ending on `fix` is an honest result, not a failed
gate.

The review gives no total and no grade, here or in any summary of it: what a
reader needs is what is still open, and the counts say that.

A craft rule id that fails at its session answer is at least P1, so it blocks
`ship`, unless `docs/decisions.md` records the user's exception. A failing
taste line may be P2.

## 4. Act on the disposition

A report without its removal test lines or its task walk, with a line that has
no verb or two, with an all-`keep` screen and no `weakest` line, or with a
disposition that is not one of the four words, is not finished: send it back to the same reviewer
before acting on anything. The disposition is the reviewer's. The builder
copies it into the REVIEW line and the DESIGN-LOCK block and never sets,
rewords or upgrades it.

- `recapture`: the evidence failed, not the design. Recapture and review again
  in full.
- `rebuild`: fidelity failed wholesale. Regenerate the named regions and review
  again in full, not as a verdict on a fix list.
- `fix`: apply every P0 and P1 fix, apart from a carried P1, and every
  removal test verdict other than `keep`. Then run a verdict pass that rules
  only on those fixes, says of each new issue whether one of the fixes caused
  it, gives the craft verdict again for what was fixed, and ends on a
  disposition of its own.
- `ship`: show the user.

At most two fix rounds inside the gate, with one exception, used once: when
the second round itself caused a P0 or P1, repair what it broke and nothing
else, and have the same reviewer look at that repair alone. The gate ends
there, whatever that look says. An older problem found late is not an
exception, and neither is a fix that was only half done: the gate ends on
`fix`.

When the reviewer is gone (the session restarted, the agent cannot be
reached), a new one takes over the verdict from `docs/review.md` and the
captures. It rules on the listed fixes and gives its own disposition. The
rounds already used still count, so a new reviewer never means a new round.
Say so in the method: `subagent, second reviewer for the verdict`.

Whatever remains goes to the user in the gate summary: first that the review
was degraded, when it was, then any P0 or P1 still open or carried. The rest stays in
`docs/review.md` as the backlog for `ITERATE polish`. On a P1 the user's
`APPROVE` accepts it: write the item and their words to `docs/decisions.md`
and set its status line. The disposition stays as the reviewer gave it. Report
at the scope actually reviewed: a verdict pass that ruled on three fixes
supports "the three fixes are resolved", not "no issues remain".

**After the last verdict** (a `ship`, or the end of the second round and its
one repair) only small edits are allowed, and the review does not run again:
every new look finds new small things, so it would never end. An edit is small
when all three hold:

1. The reviewer already listed it as open. It is not a new idea of yours.
2. It changes only the text, the colour or the spacing of one element that is
   already there.
3. It adds no element, removes none, and touches neither the layout structure
   nor the code behind an interaction. A word that a script prints is still
   text.

Everything else is large, however short the diff: leave it in the backlog for
the user. List each small edit under `## After the verdict` and put the count
in the disposition: `ship, 2 small edits after the verdict` (or `fix, ...` when
the second round ended that way; after a carried P1 it is `ship, 1 P1 to the
user, 2 small edits after the verdict`). The page is still captured once more (Gate
3, Step 22) to see that it renders; that is not a review. The user's `ITERATE`
opens the screen again.

## Reference fidelity

Runs before the review above, only when Gate 1 extracted a reference. The
builder runs it; it is a comparison, not a judgment, so it needs no
independent context.

1. **Pair.** List the elements the mockup shares with the reference: the
   largest heading, body text, the primary button at rest and hovered, a card,
   an input, a list row, the navigation. Five to eight pairs; skip what the
   reference does not have.
2. **Shoot.** Capture each pair at the same viewport width and the same scale,
   cropped to the element plus a little of its ground. The reference side comes
   from the Gate 1 screenshots or a fresh capture of the URL; the hover side from
   the Gate 1 hover shots.
3. **Compare in this order** and fix the first difference before looking at
   the next, because each one changes how the later ones read:
   1. size and weight of the largest type
   2. line height and tracking
   3. ink levels: text, secondary text, muted text against the ground
   4. lines and radii: hairline color and opacity, corner radius per element
   5. spacing inside and between elements
   6. states and timing: hover, press, focus, duration and easing
4. **Stop** when, apart from the words, the two sides could be swapped. Where
   the mockup departs from the reference on purpose (the direction contract, a
   craft rule, the user's words), leave it and name the reason. A craft rule
   listed under `## Contract overrides` in the session DESIGN.md is not a
   reason: the reference's value wins there.
5. **Do not copy.** The comparison is about finish. If a module, label set or
   action of the reference has appeared in the mockup, replace it with one
   built from this product's own data (`CR-FINISH-003`).

Write the pairs, what was fixed and what remains under `## Reference fidelity`
in `docs/review.md`. No browser tool: compare the mockup's CSS with the
contract values instead and record `evidence gap: no render`.

## 5. Write `docs/review.md`

```markdown
# Review, <surface>, <date>
Method: independent subagent[, second reviewer for the verdict][, DEGRADED: no render (<what was tried>)] | DEGRADED: single-context (<reason>)
Captures: <paths>   Evidence gaps: <list or none>
Mode: <mode>   Scope: <scope>   Disposition: <ship|fix|rebuild|recapture>[, no render][, no independent review][, <n> P1 to the user][, <n> small edits after the verdict]
Craft: <holds|gives away|not judged, no render>

## Specificity  (own: what turns false | swappable | not asked: why)
## Removal test  (thing | what the person loses without it | keep, remove or give it the job | done, when not keep; `weakest` on an all-keep screen)
## Promise check
## Directions side by side  (when more than one was built)
## Identity kept  (redesign of an existing product)
## Craft verdict
## Task walk  (task | persona | each step with its rating | worst step, by name)
## Priority issues
- [P1] <what> | why | fix | verb | status: open|fixed (<date>)|accepted by the user (<date>)|to the user, BACK G<n>
## Craft and contract failures
## Reference fidelity  (when a reference was extracted)
## After the verdict  (small edits, one line each; only when there were any)
```

Copy the removal test lines in full. A summary of them hides what was left
undone. `ITERATE polish` reads the open items here and marks them fixed. A later
review appends a new dated section rather than overwriting the old one.

Sources: the two-assessment independence, severity scale and persona walk are
adapted from impeccable by Paul Bakaus (Apache 2.0); the persona set and
wording are original. The heuristics are by Jakob Nielsen. Rating each step
from 1 to 3 and letting the worst one decide follows PURE by Nielsen Norman
Group; PURE also adds the steps up and uses three raters, and this does
neither. The correction task for a host follows Microsoft's Guidelines for
Human-AI Interaction (2019). The fidelity comparison order is adapted from
extract-taste by Julien Thibeaut (MIT).
