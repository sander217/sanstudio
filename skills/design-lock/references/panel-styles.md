# Panel styles: Glass, Expressive, Precision Dark, Physical

Gate 1 reads "Pick one" to choose; Gate 3 reads the rest only when `## Shapes`
in the session `DESIGN.md` names a panel style. Gate 1 picks it for dashboards, control consoles (a car screen, a
home or device panel, a kiosk, a player) and any screen whose main parts are
panels, and asks question 1 on every surface. Physical has its own file,
`skills/design-lock/references/physical.md`; what follows after "Pick one" is
for the other three. The numbers come from a car home screen, 1920 x 1080, built in all
three styles, and from four screens built by agents who had only these files
(a wall panel, a drone tablet, a harbour control room, a children's kiosk).
They are defaults: a contract, a reference or a session rule wins.

## Pick one

Ask in order and stop at the first yes. Write the answer and its reason in
`## Shapes`. The style never sets the tone: an instrument in Glass keeps its
precise corners.

1. **Does this job have a real situation people know by hand, whose material
   could carry this screen's own data?** A shelf, a map on the table, a
   workbench, a recipe box, a record crate. Take **Physical** when all three
   hold, and go on to question 2 when one fails:
   - you can name three facts the material carries (thickness is the page
     count, a gap is what is lent out), all from the product's real data, and
     at least one of them is carried by light, a shadow or a size, not by a
     picture or a printed word. A real-looking background is no reason;
   - the brief, a contract or the host has not already settled the look;
   - the screen is not a dense table, not watched or worked at for hours, and
     not used while driving.

   An object on an ordinary page is not a yes.
2. **Is there something worth seeing behind the panels, on a screen nobody
   watches for hours?** A map, a camera, a photo, a video, a 3D scene. Take
   **Glass**.
3. **Is it used in the dark, or watched for hours for something to change?**
   A cabin at night, a control room, a studio. Take **Precision Dark**; a map
   or chart becomes the main canvas beside solid panels. Working through a
   table all day is not watching.
4. **Is it a few large controls for everyday people, with no picture
   behind?** Take **Expressive**.
5. **None of these**, such as a dense admin table on a light ground: solid
   panels (`CR-LAYOUT-004`), and no panel style. That is a correct answer.

When Glass fails its checks below, change the tint first, most often to the
mixed one. Only when no tint both passes contrast and shows the backdrop, go
to question 3, then 4. One style per product; a dark version of an
Expressive product is still Expressive.

## Glass

The panel is a sheet over the picture. The picture has to be real: never
paint blobs or a gradient so that there is something to blur.

- **Where:** panels, docks, bars and sheets that float. Not page
  backgrounds, long text or tables; those sit on a solid surface.
- **One layer.** Only the outer panel blurs. Buttons and tiles inside it are
  a plain fill (white at 12 to 15%), never a second blur. That fill costs
  contrast, so the tint is set for the text on it, not for the bare panel.
- **Tint follows what is behind.** Over a bright area, dim it: a dark tint of
  the picture's own hue at 50 to 60% under large text, 70% or more under
  16px text or a filled control. Over an evenly dark area, lift it:
  white at 7 to 15%; a dark tint there reads as a solid black box. Over a mix
  of dark and bright, use a mid-tone of the picture's hue at 36 to 42%, with
  no `brightness()`: it lifts the dark and dims the bright. White over a mix
  fails, a lit table in a dark room took it to 3:1.
- **Moving backdrop** (a live map, a camera): any part can turn white, so the
  dark tint is 65% or more on a bare panel and 75% or more where a control
  has a fill. White text on a white patch, bare and on a 15% fill: 5.2 and
  3.8:1 at 65%, 7.2 and 4.9:1 at 75%. Coloured text stays on the bare panel.
- **Daylight takes the light sheet:** white at 65 to 72% with dark text, and
  controls filled with the dark ink at 8%. The full ink held 4.5:1 with
  solid black behind it, so it suits a moving backdrop too. A lighter second
  ink did not (3.9:1, and 3.5 on a filled control): there, use the full ink
  or raise the white to 78%. The on state is then the dark ink with white
  text, or the main colour where the taste file gives it to states.
- **Light on the edge:** one bright line inside the top edge and a faint one
  around it. This is the material, not a border (`UI-STROKE-001`).
- **On state:** solid white with dark text, and the same for the filled part
  of a slider. Several can be on at once: a state is not the primary control
  `UI-CTRL-001` counts. Where the sheet itself is the button, inset the fill
  8px so its edge survives a white picture.
- **One shadow recipe** shared by every floating panel is one shadow for
  `CR-COLOR-006`. Where small panels sit close together, use a tighter one
  for all of them (`0 12px 32px` at 28%); the large one turns to haze. The
  light sheet has its own, lighter one at every size: `0 12px 32px` at 18%.
- **These shadows are the values for glass.** A shadow limit in the taste file
  is for solid surfaces. The two do not conflict: keep the recipe here, take
  the shadow's hue from the picture, and leave the strength as written.
- **The tint below is the declared recipe** `CR-COLOR-005` asks for: copy it
  into `DESIGN.md`. Labels and figures sit on it, never running copy.
- **Leave the picture room.** About a third of it, with its subject, stays
  uncovered.

```css
.panel {                               /* still picture, large text */
  border-radius: 44px; padding: 20px;  /* a soft tone; use your ## Shapes */
  background: linear-gradient(rgb(27 43 48 / .5), rgb(20 33 38 / .6));
  backdrop-filter: blur(40px) saturate(1.7);
  box-shadow: inset 0 1.5px 0 rgb(255 255 255 / .32),
              inset 0 0 0 1px rgb(255 255 255 / .11),
              0 24px 56px rgb(7 25 29 / .35);
}
.panel.over-mix {
  background: linear-gradient(rgb(74 92 100 / .36), rgb(62 79 86 / .42));
}
.panel.over-dark {
  background: linear-gradient(rgb(255 255 255 / .14), rgb(255 255 255 / .07));
  backdrop-filter: blur(40px) saturate(1.7) brightness(1.15);
}
.panel.light {                         /* text #10262B; fallback #E6EDEE */
  background: linear-gradient(rgb(255 255 255 / .72), rgb(255 255 255 / .65));
  box-shadow: inset 0 1.5px 0 rgb(255 255 255 / .9),
              inset 0 0 0 1px rgb(255 255 255 / .35),
              0 12px 32px rgb(7 25 29 / .18);
}
@media (prefers-reduced-transparency: reduce) {
  .panel, .panel.over-mix, .panel.over-dark {
    background: #1D3036; backdrop-filter: none;
  }
  .panel.light { background: #E6EDEE; backdrop-filter: none; }
}
@supports not (backdrop-filter: blur(1px)) {
  .panel, .panel.over-mix, .panel.over-dark { background: #1D3036; }
  .panel.light { background: #E6EDEE; }
}
```

## Expressive

Colour and shape do the grouping, so there are no shadows, lines or blur. The
panels are flat, so a dark one is not an elevated surface (`CR-COLOR-006`).

- **Each main panel owns one colour.** Two or three container colours, one of
  them dark, on a quiet ground. This is a `Changed` line for `CR-COLOR-001`
  in the session rules. No purple by default.
- **Size says what matters.** The main figure and the main control are about
  twice the size of the rest, in the heaviest weight of a friendly face. That
  is one figure and one control per screen; every other label stays at the
  reading size. A big control is mostly room: its label fills about a quarter
  of its height (`CR-SPACE-003`).
- **Shape carries state.** Resting controls are round; the selected one turns
  into a rounded square and takes the strong colour. A shape change always
  comes with a colour or text change. Several can be selected at once; as in
  Glass, a state is not the primary control `UI-CTRL-001` counts.
- **One special shape per screen,** on the main action only (a soft
  scalloped circle, for example). Never behind text.
- **Contrast corner:** where two panels meet, one corner may drop to about a
  third of the panel's radius, so the pair reads as a pair. That one corner is
  outside the size rule in `CR-RADIUS-001`.

## Precision Dark

This pack's own name for a dark instrument look; there is no outside
standard behind it. It is quiet because every step is measured.

- **Four surface steps in one hue,** each a little lighter: ground, panel,
  control, selected. For example `#0D1214`, `#1A2225`, `#263034`, `#374347`:
  about 1.2:1 from each to the next, less and the panels run together. No
  shadows, no pure black.
- **One accent, for what is live now:** the route, the active item, a value
  that is on. Warm amber suits night use, except on a screen that raises
  alarms: there amber and red belong to the alarms and the accent is a cool
  one. No glow.
- **Tight and aligned.** Gaps of 8px between panels, panels docked to the
  screen edge (corners on that edge are square), tabular figures on a shared edge, hairlines (white at 8%)
  between rows of the same panel.
- **Weight stays at regular and medium,** titles included (this replaces the
  semibold in `CR-OPERATE-003`). Size ranks the figures.
- **Exact marks:** a segmented bar or a ruled scale for a quantity, with its
  figure printed beside it.

## Check on the render

- Contrast (`CR-COLOR-002`) is measured on the picture, not on the token: hide
  the text, read the pixels behind each label and take the worst one. Check
  it with every on/off control off as well; that is usually the harder state.
- On a moving backdrop, repeat it with plain white and near-black behind the
  panels.
- Glass still shows the backdrop in every panel, judged on the real picture
  and not on the white and near-black tests. A panel you cannot see through
  there is a failed Glass panel, whatever its CSS says. When only a pale, even
  picture is behind it, keep the contrast and give the picture deeper tones,
  or make that one panel solid and record it.
- The solid fallback is captured once, from a temporary copy with its media
  query forced on, and holds the same layout.
- Corners pass `CR-RADIUS-001`: tone, size steps, nesting.

Sources, read 2026-12: Apple Human Interface Guidelines, Materials
(developer.apple.com/design/human-interface-guidelines/materials); Material
Design 3, Shape (m3.material.io/styles/shape/corner-radius-scale).
