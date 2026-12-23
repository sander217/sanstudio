# Panel styles: Glass, Expressive, Precision Dark

Read this only when `## Shapes` in the session `DESIGN.md` names a panel
style. Gate 1 picks it for dashboards, control consoles (a car screen, a
home or device panel, a kiosk, a player) and any screen whose main parts are
panels. The numbers come from a car home screen, 1920 x 1080, built in all
three styles, and a living-room wall panel, 1280 x 800, built in Glass. They
are defaults: a contract, a reference or a session rule wins.

## Pick one

Ask in order and stop at the first yes. Write the answer and its reason in
`## Shapes`.

1. **Is there something worth seeing behind the panels?** A map, a camera, a
   photo, a video, a 3D scene, the person's own content. Take **Glass**.
2. **Is it used in the dark, or watched for hours?** A cabin at night, a
   control room, a studio. Take **Precision Dark**.
3. **Is it a few large controls for everyday people, with no picture
   behind?** Take **Expressive**.
4. **None of these**, such as a dense admin table on a light ground: solid
   panels (`CR-LAYOUT-004`), and no panel style. That is a correct answer.

When 1 and 2 are both true, the length of a look decides: short looks (a
driver, a visitor) take Glass, hours of watching take Precision Dark, and the
map or chart becomes the main canvas beside solid panels.

When Glass fails its checks below, change the tint first, most often to the
mixed one. Only when no tint both passes contrast and shows the backdrop, go
to question 2, then 3. One style per product; a dark version of an
Expressive product is still Expressive.

## Glass

The panel is a sheet over the picture. The picture has to be real: never
paint blobs or a gradient so that there is something to blur.

- **Where:** panels, docks, bars and sheets that float. Not page
  backgrounds, long text or tables; those sit on a solid surface.
- **One layer.** Only the outer panel blurs. Buttons and tiles inside it are
  a plain fill (white at 12 to 15%), never a second blur.
- **Tint follows what is behind.** Over a bright area, dim it: a dark tint of
  the picture's own hue at 50 to 60%. Over an evenly dark area, lift it:
  white at 7 to 15%; a dark tint there reads as a solid black box. Over a mix
  of dark and bright, use a mid-tone of the picture's hue at 36 to 42%, with
  no `brightness()`: it lifts the dark and dims the bright. White over a mix
  fails, a lit table in a dark room took it to 3:1.
- **Moving backdrop** (a live map, a camera): any part can turn white, so the
  dark tint is 65% or more under white text. At 50% white text on a white
  patch falls to 3.3:1, at 65% it holds 5.2:1.
- **Light on the edge:** one bright line inside the top edge and a faint one
  around it. This is the material, not a border (`UI-STROKE-001`).
- **On state:** solid white with dark text, and the same for the filled part
  of a slider. Several can be on at once: a state is not the primary control
  `UI-CTRL-001` counts.
- **One shadow recipe** shared by every floating panel is one shadow for
  `CR-COLOR-006`.
- **Leave the picture room.** About a third of it, with its subject, stays
  uncovered.

```css
.panel {
  border-radius: 44px; padding: 20px;               /* inner controls: 24px */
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
@media (prefers-reduced-transparency: reduce) {
  .panel, .panel.over-mix, .panel.over-dark {
    background: #1D3036; backdrop-filter: none;
  }
}
@supports not (backdrop-filter: blur(1px)) {
  .panel, .panel.over-mix, .panel.over-dark { background: #1D3036; }
}
```

## Expressive

Colour and shape do the grouping, so there are no shadows, lines or blur.

- **Each main panel owns one colour.** Two or three container colours, one of
  them dark, on a quiet ground. This is a `Changed` line for `CR-COLOR-001`
  in the session rules. No purple by default.
- **Size says what matters.** The main figure and the main control are
  clearly larger than the rest, in the heaviest weight of a friendly face.
- **Shape carries state.** Resting controls are round; the selected one turns
  into a rounded square and takes the strong colour. A shape change always
  comes with a colour or text change.
- **One special shape per screen,** on the main action only (a soft
  scalloped circle, for example). Never behind text.
- **Contrast corner:** where two panels meet, one corner may drop to about a
  third of the panel's radius, so the pair reads as a pair.

## Precision Dark

This pack's own name for a dark instrument look; there is no outside
standard behind it. It is quiet because every step is measured.

- **Four surface steps in one hue,** each a little lighter: ground, panel,
  control, selected. For example `#12181A`, `#181F22`, `#222B2E`, `#323D41`.
  No shadows, no pure black.
- **One accent, for what is live now:** the route, the active item, a value
  that is on. Warm amber suits night use. No glow.
- **Tight and aligned.** Gaps of 8px between panels, panels docked to the
  screen edge, tabular figures on a shared edge, hairlines (white at 8%)
  between rows of the same panel.
- **Weight stays at regular and medium.** Size ranks the figures.
- **Exact marks:** a segmented bar or a ruled scale for a quantity, with its
  figure printed beside it.

## Check on the render

- Contrast (`CR-COLOR-002`) is measured on the picture, not on the token: hide
  the text, read the pixels behind each label and take the worst one. Check
  it with every control off as well; that is usually the harder state.
- On a moving backdrop, repeat it with plain white and near-black behind the
  panels.
- Glass still shows the backdrop in every panel. A panel you cannot see
  through is a failed Glass panel, whatever its CSS says.
- The solid fallback is captured once, from a temporary copy with its media
  query forced on, and holds the same layout.
- Corners pass `CR-RADIUS-001`: tone, size steps, nesting.

Sources, read 2026-12: Apple Human Interface Guidelines, Materials
(developer.apple.com/design/human-interface-guidelines/materials); Material
Design 3, Shape (m3.material.io/styles/shape/corner-radius-scale).
