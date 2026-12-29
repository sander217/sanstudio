# Physical, lit in the page

Read this after `physical-render.md`, which has the parts, when a Physical
screen is made the first way in `physical.md`. Blender renders the still ground
once and one of each thing that moves, and saves what they are, not how they
look in one light: colour, slope, height and gloss. The page puts the things
where the data says and does the sun, the lamps and every shadow itself.

So any amount, any hour and any lamp is the same four small pictures. Three
phone screens made this way, each one file with everything inside: a till
where the length of a coin stack's shadow is the amount (167 KB), a house whose
lamps light its rooms (717 KB) and a shelf of 26 books (845 KB). At 1170 x 2532
on a laptop a frame takes 3 to 5 ms at rest and mostly 5 to 10 while something
moves. A cabinet with ten pots in it, seen a little from above, is 1 MB and
takes 13 while the sun is dragged. No phone has been tried: say so, and try one before promising it.

What it cannot do: there is one front at each point, so nothing turns to show
its back. Glass, water and large chrome are out. Those are the second way.

**Flat on a table, or standing in a niche.** Sheets, coins and books on a table
need only `maps()`. Things that stand on a shelf need three more, or their
shadows stick to them as if they were carved out of the wall: `view()` before
building, `maps(..., back=True)` for the things with air behind them, and
`air()` for the light that goes from the shelf onto the pot. `physical-detail.md`
has a scene made so.

## Order of work

1. **Split the scene.** The base is everything that never moves. The parts are
   one of each thing that does (one coin, not a stack; each book), laid out side by side
   on an empty page with 4px between them, standing at height 0.
2. **Render both** at `1 16` to find mistakes, at `2 48` for the crops
   `physical-render.md` asks for, then once at `3 64`: about 15 seconds a picture
   on a laptop. `maps()` writes them all into `out/maps.js`.
3. **Light it.** Start from the row closest to your scene under "Values that held". Only then
   place the words: they sit on the lit picture.
4. **Deliver one file.** Paste `maps.js` and the program into the page. A
   browser will not read a picture beside a page opened from disk into WebGL.

## The maps

Add this below the parts in `scene.py`. It needs nothing but Blender.

```python
import os, json, base64, OpenImageIO as oiio
JS = os.path.abspath(OUT) + '/maps.js'; MAPS = json.loads(open(JS).read()[13:]) if os.path.exists(JS) else {}; V = S.view_layers[0]; V.use_pass_normal = V.use_pass_z = V.use_pass_diffuse_color = V.use_pass_glossy_color = True; V.cycles.denoising_store_passes = True

def field(x0, y0, x1, y1, fn, mat, step=.4):
    """a height map as real geometry: fn(X, Y) gives the height in px at every point, nan where there is nothing (coins, spines, cushions, a counter with hollows)"""
    Y, X = np.meshgrid(np.arange(y0, y1 + step / 2, step), np.arange(x0, x1 + step / 2, step), indexing='ij'); Z = fn(X, Y); h, w = Z.shape; i = np.arange(h * w).reshape(h, w); q = np.stack([i[:-1, :-1], i[1:, :-1], i[1:, 1:], i[:-1, 1:]], -1).reshape(-1, 4); q = q[~np.isnan(Z.ravel()[q]).any(1)]; n = len(q)
    me = bpy.data.meshes.new('f'); me.vertices.add(h * w); me.vertices.foreach_set('co', np.stack([X * U, -Y * U, np.nan_to_num(Z) * U], -1).astype(np.float32).ravel()); me.loops.add(n * 4); me.loops.foreach_set('vertex_index', q.ravel().astype(np.int32)); me.polygons.add(n); me.polygons.foreach_set('loop_start', np.arange(0, n * 4, 4, dtype=np.int32)); me.polygons.foreach_set('use_smooth', np.full(n, True)); me.update(calc_edges=True); me.materials.append(mat); link(bpy.data.objects.new('f', me))

def turned(x, y, half, mat, teeth=0, depth=0., n=720):
    """a round thing from its half section [(radius, height), ...], outside in, last radius 0: knob, plate, lamp foot, table. teeth cut depth px into the outer wall"""
    a = np.arange(n) / n * 2 * math.pi; R = max(r for r, _ in half); vs = np.concatenate([np.c_[(x + (r - depth * (np.sin(a * teeth) > 0) * (r > R - 2)) * np.cos(a)) * U, -(y + (r - depth * (np.sin(a * teeth) > 0) * (r > R - 2)) * np.sin(a)) * U, np.full(n, z * U)] for r, z in half])
    fs = [(i * n + j, (i + 1) * n + j, (i + 1) * n + (j + 1) % n, i * n + (j + 1) % n) for i in range(len(half) - 1) for j in range(n)]; me = bpy.data.meshes.new('t'); me.from_pydata(vs.tolist(), [], fs); me.polygons.foreach_set('use_smooth', np.full(len(fs), True)); me.materials.append(mat); link(bpy.data.objects.new('t', me))

def standing(x, y, half, mat, tilt=.32, n=160):
    """a round thing on its foot at x, y, seen from the front and tilt radians from above: jar, cup, bottle, lamp. half: [(radius, height), ...] from the foot up, over the lip and down inside, drawn through softly; its front reaches z = the largest radius"""
    p = np.array(half, float); q = np.r_[p[:1] * 2 - p[1:2], p, p[-1:] * 2 - p[-2:-1]]; s = np.linspace(0, 1, 9)[:-1, None]; o = [.5 * (2 * b + (c - a) * s + (2 * a - 5 * b + 4 * c - d) * s ** 2 + (3 * b - a - 3 * c + d) * s ** 3) for a, b, c, d in zip(q, q[1:], q[2:], q[3:])]; q = np.r_[np.concatenate(o), p[-1:]]; a = np.arange(n) / n * 2 * math.pi; c, t = math.cos(tilt), math.sin(tilt)
    vs = np.concatenate([np.c_[x + max(r, .01) * np.cos(a), y - h * c + max(r, .01) * np.sin(a) * t, max(r, .01) * np.sin(a) * c + h * t] for r, h in q]) * [U, -U, U]; fs = [(i * n + (j + 1) % n, i * n + j, (i + 1) * n + j, (i + 1) * n + (j + 1) % n) for i in range(len(q) - 1) for j in range(n)]
    me = bpy.data.meshes.new('s'); me.from_pydata(vs.tolist(), [], fs); me.polygons.foreach_set('use_smooth', np.full(len(fs), True)); me.materials.append(mat); link(bpy.data.objects.new('s', me))

def rounded(x, y, w, h, r, k=10):
    """the outline of a rounded box, for sheet()"""
    a = np.linspace(0, math.pi / 2, k); return np.concatenate([np.c_[cx + r * np.cos(a + q * math.pi / 2), cy + r * np.sin(a + q * math.pi / 2)] for q, (cx, cy) in enumerate([(x + w - r, y + h - r), (x + r, y + h - r), (x + r, y + r), (x + w - r, y + r)])])

def wood(color, angle=0, seed=9, rings=.46, pitch=9., rough=.5):
    """a planed board: growth rings pitch px apart that wander, and open pores along them. angle 0 or 90"""
    q = (yy if angle == 0 else xx) / pitch + noise(30, 400, seed, 1.9, angle, 9) * .62; q -= np.floor(q); ring = np.exp((q - 1) / .22) + np.exp(-q / .05); fine, pore = noise(.8, 6, seed + 1, .4, angle, 30), np.clip(noise(.7, 5, seed + 2, .3, angle, 14) - 1.35, 0, 1.4)
    return mapped(lin(color) * np.clip(1.04 - rings * ring + .075 * fine + .08 * noise(60, 500, seed + 3, 1.6, angle, 4) - .42 * pore, .3, 1.6)[..., None], -.05 * ring + .015 * fine - .16 * pore, rough)

def clear():
    """empty the scene of everything that has a shape"""
    for o in [o for o in S.objects if o.type in ('MESH', 'CURVE')]: bpy.data.objects.remove(o)

def webp(a, quality):
    """a map of values 0 to 1 as an inline picture; quality 100 keeps every value"""
    h, w = a.shape[:2]; q = np.ones((h, w, 4), np.float32); q[..., :3] = a if a.ndim == 3 else a[..., None]; f = os.path.abspath(OUT) + '/map.webp'
    i = bpy.data.images.new('w', w, h, alpha=False); i.pixels.foreach_set(q[::-1].ravel()); i.file_format = 'WEBP'; i.save(filepath=f, quality=quality); bpy.data.images.remove(i); b = open(f, 'rb').read(); os.remove(f); return 'data:image/webp;base64,' + base64.b64encode(b).decode()

SLANT = None; V.use_pass_diffuse_direct = V.use_pass_diffuse_indirect = True; near = lambda v, f: (lambda q: f.reduce([q[1 + j:q.shape[0] - 1 + j, 1 + i:q.shape[1] - 1 + i] for j in (-1, 0, 1) for i in (-1, 0, 1)]))(np.pad(v, 1, 'edge')); srgb = lambda c: np.where(c <= .0031308, c * 12.92, 1.055 * np.maximum(c, 1e-6) ** (1 / 2.4) - .055)
def view(slant=.3, back=False):
    """for things that stand in a niche or on a shelf: seen a little from above, upright faces stay flat and a thing z px closer sits slant * z lower on the page. Call it once before building"""
    global SLANT; SLANT = slant; far = 600.; s = -1 if back else 1; c = cam.data; c.type = 'PERSP'; c.lens = 36 * far / (H * U); c.clip_start = 100; c.clip_end = 2000; c.shift_y = -slant * far / (H * U) * s; cam.location = (W * U / 2, -H * U / 2 + slant * far * s, far * s); cam.rotation_euler = (0, math.pi if back else 0, 0)

def passes(name):
    """renders, and gives back a function that hands out one pass"""
    R = S.render; I = R.image_settings; p = os.path.abspath(OUT) + '/'; os.makedirs(p, exist_ok=True); R.use_border = False
    if hasattr(I, 'media_type'): I.media_type = 'MULTI_LAYER_IMAGE'
    I.file_format = 'OPEN_EXR_MULTILAYER'; I.color_depth = '32'; R.filepath = p + name + '.exr'; bpy.ops.render.render(write_still=True); f = p + next(x for x in os.listdir(p) if x.startswith(name) and x.endswith('.exr'))
    im, A, N, i = oiio.ImageInput.open(f), [], [], 0
    while im.seek_subimage(i, 0): s = im.spec(); A.append(np.asarray(im.read_image(i, 0, 0, s.nchannels, 'float'), np.float32)); N += list(s.channelnames); i += 1          # the file has one part per pass
    im.close(); os.remove(f); A = np.concatenate(A, -1)
    if hasattr(I, 'media_type'): I.media_type = 'IMAGE'
    I.file_format = 'WEBP'; I.quality = 82; return lambda k, c: np.stack([A[..., N.index('ViewLayer.' + k + '.' + x)] for x in c], -1) if len(c) > 1 else A[..., N.index('ViewLayer.' + k + '.' + c)]
def keep(): open(JS, 'w').write('const MAPS = ' + json.dumps(MAPS))

def maps(name, alone=False, colour=82, slope=70, back=False):
    """one render of what stands in the scene, under a plain white sky and no lamp: its colour, slope, height and gloss go into MAPS[name]. alone: parts on an empty page, cut out. back: things with air behind them, seen from behind as well (after view())"""
    sun.data.energy = 0; sky[1].default_value = 1; S.render.film_transparent = alone; pure = SLANT is not None; was = C.max_bounces, C.use_denoising
    if pure: C.max_bounces, C.use_denoising = 0, False
    else: sky[0].default_value = (1, 1, 1, 1)
    g = passes(name); c, a, d, s, n, z, ro = g('Combined', 'RGB'), g('Combined', 'A'), g('Diffuse Color', 'RGB'), g('Glossy Color', 'RGB'), g('Normal', 'XYZ'), (cam.location.z - g('Depth', 'Z')) / U, g('Denoising Roughness', 'X'); on = (a > .5) & (z > -1e4)
    metal = (s.max(-1) > .25) & (d.max(-1) < .12); c = np.where(metal[..., None], s, d) if pure else c; c = c / np.maximum(a, .05)[..., None] if alone or not pure else c; c = c if pure else np.where(metal[..., None], s * np.clip(c.max(-1) / np.maximum((d + s).max(-1), .02), .3, 1)[..., None], c); c = np.clip(np.nan_to_num(c), 0, 1)
    m, e = on.copy(), [(1, 0), (-1, 0), (1, 1), (-1, 1)]
    for _ in range(0 if on.all() else 6): k = sum(np.roll(m, *q).astype(int) for q in e); t = sum(np.roll(c * m[..., None], *q) for q in e); f = ~m & (k > 0); c[f] = t[f] / k[f][:, None]; m |= f          # colours run out past the edge, so it never picks up black
    c[~m] = c[on].mean(0); z = np.where(on, z, z[on].min()); z = z if back else near(near(z, np.minimum), np.maximum)          # loose hairs would throw dotted shadows
    lo, hi = float(z[on].min()) - .5, float(z[on].max()) + .5; zb = z
    if back: view(SLANT, True); zb = (cam.location.z + passes(name + 'b')('Depth', 'Z'))[:, ::-1] / U; view(SLANT); ok = (zb < 1e4) & on; lo = min(lo, float(zb[ok].min()) - .5); zb = np.where(ok, zb, z - 1)
    S.render.film_transparent = False; C.max_bounces, C.use_denoising = was; q = lambda v: np.where(on, 1 + np.round(np.clip((v - lo) / (hi - lo), 0, 1) * 254), 0) / 255
    MAPS[name] = dict(Z0=lo, Z1=hi, col=webp(srgb(c), colour), nrm=webp(np.concatenate([n[..., 0] * on, -n[..., 1] * on], 1) * .5 + .5, slope), hgt=webp(np.stack([q(z), q(zb), 0 * z], -1) if back else q(z), 100), gls=webp((np.where(metal, 1 - .5 * ro, .5 - .5 * ro) * on)[::2, ::2], 80), **(dict(back=1) if back else {}))
    print('##', name, 'heights', round(lo, 1), round(hi, 1), 'KB', {k: len(v) * 3 // 4000 for k, v in MAPS[name].items() if isinstance(v, str)}, flush=True); keep()

def air(suns):
    """the light that has gone from one thing to the next, with everything in place. suns: {'sky': None, '9': (x, y, z) towards the sun at 9, ...}, five to eight of them. One small picture each goes into MAPS['air']"""
    nt = S.world.node_tree; tc, sp, mr, rp = (nt.nodes.new('ShaderNode' + k) for k in ('TexCoord', 'SeparateXYZ', 'MapRange', 'ValToRGB')); mr.inputs[1].default_value = -1; e = rp.color_ramp.elements; e[0].position, e[1].position = .3, .72; e[0].color, e[1].color = (.20, .175, .15, 1), (.92, 1., 1.12, 1)          # a floor below, a window's sky above
    for a, b in ((tc.outputs['Generated'], sp.inputs[0]), (sp.outputs[1], mr.inputs[0]), (mr.outputs[0], rp.inputs[0]), (rp.outputs[0], sky[0])): nt.links.new(a, b)
    R = S.render; was = C.max_bounces, C.use_denoising, C.samples, R.resolution_x, R.resolution_y; C.max_bounces, C.use_denoising, C.samples, R.resolution_x, R.resolution_y = 6, False, 400, round(W * 1.5), round(H * 1.5); C.sample_clamp_indirect = 8; o = MAPS['air'] = {}          # small and slow: it is soft, but it must not be grainy
    for k, to in suns.items():
        if to is None: sun.data.energy, sky[1].default_value = 0, 1
        else: sky[1].default_value = 0; sun.data.energy = math.pi; sun.data.color = (1, 1, 1); sun.data.angle = math.radians(2); sun.rotation_euler = Vector((to[0], -to[1], to[2])).to_track_quat('Z', 'Y').to_euler()
        g = passes('air'); a = g('Diffuse Indirect', 'RGB') + (g('Diffuse Direct', 'RGB') if to is None else 0); n, z = g('Normal', 'XYZ'), g('Depth', 'Z') / U
        for d in (1, 1, 2) if to is None else (1, 2, 4):          # smooth the grain away, never across an edge
            t = np.zeros_like(a); w = np.zeros(z.shape)
            for y in (-1, 0, 1):
                for x in (-1, 0, 1): f = (y * d, x * d); q = np.exp(-abs(np.roll(z, f, (0, 1)) - z) / 1.6) * np.clip((np.roll(n, f, (0, 1)) * n).sum(-1), 0, 1) ** (16 if to is None else 6) * (2 - abs(y)) * (2 - abs(x)); t += np.roll(a, f, (0, 1)) * q[..., None]; w += q
            a = t / np.maximum(w, 1e-6)[..., None]
        top = float(np.percentile(a, 99.7)); o[k] = [round(top, 4), webp(srgb(np.clip(a / top, 0, 1)), 72)]; print('## air', k, round(top, 3), 'KB', len(o[k][1]) * 3 // 4000, flush=True)
    C.max_bounces, C.use_denoising, C.samples, R.resolution_x, R.resolution_y = was; keep()
```

And a small scene to test with: a tray, a coin and a knob. Build your own in its
place.

```python
board = wood('#74503A'); tray = rounded(24, 300, 342, 250, 14); sheet([np.array([[-M, -M], [W + M, -M], [W + M, H + M], [-M, H + M]], float), tray], -30, 0, board, 1.4); sheet([rounded(14, 290, 362, 270, 20)], -20, -12, plain('#3A4148', 1.))
well = rounded(299, 645, 62, 62, 31); sheet([rounded(297, 643, 66, 66, 33), well], 0, 3, plain('#B98A45', .3, 1.), .8); maps('base'); clear()

def coin(X, Y, R=20):
    d, a = np.hypot(X - 40, Y - 40), np.arctan2(Y - 40, X - 40); rim = .6 * np.exp(-((d - R * .93) / (R * .055)) ** 2); beads = .3 * np.clip(1 - ((d - R * .8) / (R * .045)) ** 2, 0, 1) * np.clip(np.cos(a * 52) * 1.4, 0, 1); bar = .6 * np.clip(3 - np.maximum(abs(X - 40) - 1.2, abs(Y - 40) - R * .4), 0, 1)
    return np.where(d <= R, 2.4 + .05 * R * (1 - (d / R) ** 2) + rim + beads + bar, np.nan)
field(19, 19, 61, 61, coin, plain('#C99A4B', .3, 1.), .16)
turned(120, 40, [(24, 0), (24, 12), (23, 14), (21, 15), (19, 14.4), (17, 13.6), (0, 13)], plain('#2B2D30', .35), 60, .6); maps('parts', True, 86, 80)
```

## The page

The page keeps its state in plain numbers and has one function that draws:

```html
<!doctype html><html lang="en"><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>Tips</title>
<style>body{margin:0;font:400 15px/20px "Avenir Next Condensed","Roboto Condensed",sans-serif;color:#fff}main{position:relative;width:390px;height:844px;overflow:hidden;background:#6B4C35;touch-action:none}canvas{position:absolute;width:390px;height:844px}.bare canvas{display:none}
p,h1{position:absolute;margin:0;left:24px}button{position:absolute;border:0;background:none;font:inherit;color:inherit;text-align:center}</style>
<main id="ph"><canvas id="cv" aria-hidden="true"></canvas><h1 style="top:56px;font-size:22px">Tips tonight</h1><p id="sum" style="top:92px;font-size:60px;line-height:64px" aria-live="polite"></p><div id="names"></div><button id="lamp" style="left:286px;top:632px;width:88px;height:88px" aria-label="Lamp"></button><p style="top:668px">Tap a name to add a coin, the knob for the lamp</p></main>
<script src="maps.js"></script><script src="stage.js"></script><script>
const $ = i => document.getElementById(i), P = [['Ana', 9], ['Bo', 4], ['Chi', 14]].map(([n, v], i) => ({ n, v, s: v, y: 356 + i * 74 })), calm = matchMedia('(prefers-reduced-motion: reduce)').matches;
let st = null, on = 0, glow = 0, raf = 0; const ease = (a, b) => calm || Math.abs(b - a) < .002 ? b : a + (b - a) * .18, ask = () => { raf ||= requestAnimationFrame(draw); };
$('names').innerHTML = P.map(p => `<button style="left:290px;top:${p.y - 24}px;width:66px;height:48px">${p.n}</button>`).join('');
const words = () => { $('sum').textContent = '$' + P.reduce((a, p) => a + p.v, 0); $('lamp').setAttribute('aria-pressed', !!on); };
function draw() {                                                  // the only place that draws: ease every value, place, light, go on while something moves
  raf = 0; let busy = false; const go = (a, b) => { const n = ease(a, b); if (n !== b) busy = true; return n; }; P.forEach(p => p.s = go(p.s, p.v)); glow = go(glow, on);
  const things = [{ set: 'base' }, { set: 'parts', r: [94, 14, 52, 52], x: 304, y: 650, z: -2 * glow, turn: glow * 2 }]; for (const p of P) for (let k = 0; k < Math.ceil(p.s); k++) things.push({ set: 'parts', r: [19, 19, 42, 42], x: 40 + Math.sin(k * 7) * .8, y: p.y - 21 + Math.cos(k * 5) * .8, z: -12 + Math.min(k, p.s - 1) * 2.6, turn: k * 2.4 });
  if (st) { st.place(things); st.light({ sun: { to: [-1, -.25, .42], c: [1.5, 1.2, .9], blur: .01 }, sky: [.3, .32, .37], room: [1, .95, .88], soft: { to: [-.5, -.5, .7], c: [.1, .1, .1] }, lamps: [{ at: [330, 250, 90], c: [.9, .62, .34], on: glow, blur: .06 }], near: 900 }); }
  if (busy) ask(); }
[...$('names').children].forEach((b, i) => b.onclick = () => { P[i].v++; words(); ask(); }); $('lamp').onclick = () => { on = 1 - on; words(); ask(); };
words(); stage($('cv'), 390, 844, MAPS, { again: ask }).catch(() => null).then(s => { st = s; document.body.classList.toggle('bare', !s); ask(); });
</script></html>
```

- `place([...])` takes every thing on the page, base first. `r` is its box in
  the set's own page, `x`, `y` the top left corner where it goes, `z` how high
  it is lifted, `turn` radians, `tint` a colour to multiply with, `hot` 0 to 1 how
  much of its colour it gives off by itself: a bulb, a coil, an ember. Keep the lamp
  beside it low, for a wall brighter than the bulb kills the glow. The base is one
  thing, so whatever glows is a part. The highest thing wins, so order does not
  matter. Call it each frame: it redraws only what changed.
- `light({...})`: `to` points at the light, x right, y down, z towards the person. `c` is its
  strength per channel, `blur` how soft its shadows get. `sky` comes from
  everywhere, `soft` is the big window, `room` is what metal mirrors. A lamp has
  a place `at`, its full `c`, `on` from 0 to 1, or one value per channel when it
  changes colour, and `globe`, the radius of a milk glass ball drawn there. Change
  `on`, not `c`: `c` and `at` recast every shadow on the page. A lamp that travels,
  or sits in a `hot` thing that would stand in its light, takes `shadow: false`. `near` flattens the bright spot under lamps, `glow`
  puts a haze round them, `shade` is how dark corners and contact get.
- With `view(.3)`, `stage()` gets `{ slant: .3, air: MAPS.air }` and the sets
  without `air`. `air: [['sky', [r, g, b]], ['9', ...], ['10.5', ...]]` in
  `light()` mixes the pictures of bounced light, four at most: the sky at its
  strength, then the two hours either side of now, each at the sun's `c` times its
  share. It takes the place of `sky`, which still has to be given.
- `sun.window: { far: 750, pane: [250, 330], bar: 17, soft: .0055 }` hangs a
  window between the sun and the page, px away. The shadow of its bars crosses
  wall, shelf and pots in one line, and that ties them into one place.
- `wet: [y, soft, k]` on a thing darkens it and makes it shine below page height
  y: damp clay, a filled jar, a dipped brush.
- `lean: [x, y]` shifts the view a little, up to .08 each way; past .1 cut edges
  smear. Following the pointer or a phone's tilt is parallax, which
  `CR-MOTION-003` rules out, so it stays 0 unless the person asked for depth
  that answers the hand. Then write their words in `docs/decisions.md`, and keep
  0 for reduced motion.
- `paint('parts', g => ...)` prints on a set before it is lit: titles on spines,
  a band, a stripe. Words that belong to a moving thing and can change go there, in
  the page as text too; fixed ones wear better printed in the model (`physical-detail.md`).
  Call it again in `again`, or the words are gone after the browser drops the picture.
- `press(g => ...)` sinks lines or words into the things that carry `press`, 0 to
  1, without a new render: black is flat, white is deepest, drawn in page px. For
  what the subject leaves on the ground. Call it again in `again` too.
- `stage(..., { crowd: 1 })` lets things that stand close keep the bounced light of
  `air` from each other, so rows of books or letters get a dark line between them.
- `look(x, y, w, h)` gives how bright the lit picture is behind some words, 0 to
  1. Above .18 dark ink reads better, below it white. Ask once the light has settled.
- `stage()` gives null without WebGL2. Hide the canvas then: the ground colour,
  the words and the controls have to be enough.

```js
/* A page of real things. Every set brings four small maps (colour, slope, height, gloss) from one Blender render; this puts its things
   at any place and height, then lights the lot: sun, sky, up to eight lamps, shadows, contact shade, metal.
   Units are page px, y down, z towards the eye. o.slant: the view from a little above, the same number as view() in Blender; o.air: MAPS.air, the light that has bounced. o.crowd: 0 to 1, how much things standing close together keep that light from each other. Gives null when the browser cannot. o.again() is called after the picture was lost and rebuilt. */
async function stage(cv, W, H, sets, o = {}) {
  const st = await build(cv, W, H, sets, o); if (!st) return null;
  cv.addEventListener('webglcontextlost', e => e.preventDefault()); cv.addEventListener('webglcontextrestored', async () => { Object.assign(st, await build(cv, W, H, sets, o)); o.again?.(); }); return st;
}
async function build(cv, W, H, sets, o) {
  const gl = cv.getContext('webgl2', { antialias: false, alpha: false, powerPreference: 'high-performance' }); if (!gl || !(gl.getExtension('EXT_color_buffer_float') || gl.getExtension('EXT_color_buffer_half_float'))) return null; gl.getExtension('OES_texture_float_linear');
  const S = o.scale || Math.min(3, Math.max(2, devicePixelRatio || 1)), w = cv.width = Math.round(W * S), h = cv.height = Math.round(H * S), T = 6, tw = Math.ceil(W / T), th = Math.ceil(H / T);
  const V3 = '#version 300 es\nprecision highp float;precision highp int;precision highp sampler2D;\n', full = V3 + 'const vec2 q[3]=vec2[3](vec2(-1),vec2(3,-1),vec2(-1,3));out vec2 uv;void main(){vec2 p=q[gl_VertexID];uv=vec2(p.x*.5+.5,.5-p.y*.5);gl_Position=vec4(p,0,1);}';
  const prog = (a, b) => { const p = gl.createProgram(); for (const [t, s] of [[gl.VERTEX_SHADER, a], [gl.FRAGMENT_SHADER, b]]) { const x = gl.createShader(t); gl.shaderSource(x, s); gl.compileShader(x); if (!gl.getShaderParameter(x, gl.COMPILE_STATUS)) throw Error(gl.getShaderInfoLog(x)); gl.attachShader(p, x); } gl.linkProgram(p); const u = {}; return { p, vs: a, u: k => u[k] ??= gl.getUniformLocation(p, k) }; };
  /* 1. put the things in place: the higher one wins */
  const put = prog(V3 + `layout(location=0) in vec4 r;layout(location=1) in vec4 at;layout(location=2) in vec4 tint;layout(location=3) in vec4 wet;uniform vec2 P,A;out vec2 t,pg;flat out vec4 k,wt;flat out vec2 cs;flat out float dz;
void main(){vec2 c=vec2(gl_VertexID&1,gl_VertexID>>1);t=(r.xy+c*r.zw)/A;vec2 d=(c-.5)*r.zw;cs=vec2(cos(at.w),sin(at.w));d=vec2(d.x*cs.x-d.y*cs.y,d.x*cs.y+d.y*cs.x);vec2 p=(at.xy+r.zw*.5+d)/P;pg=p*P;wt=wet;k=tint;dz=at.z;gl_Position=vec4(p.x*2.-1.,p.y*2.-1.,0,1);}`,
    V3 + `in vec2 t,pg;flat in vec4 k,wt;flat in vec2 cs;flat in float dz;uniform sampler2D tC,tN,tH,tG,tQ;uniform float Z0,Z1,SL;layout(location=0) out vec4 c;layout(location=1) out vec4 n;layout(location=2) out vec4 z;
float v1(vec2 p){vec2 i=floor(p),f=fract(p);f=f*f*(3.-2.*f);
#define R(a) fract(sin(dot(i+a,vec2(127.1,311.7)))*43758.5)
 return mix(mix(R(vec2(0,0)),R(vec2(1,0)),f.x),mix(R(vec2(0,1)),R(vec2(1,1)),f.x),f.y);}
void main(){float e=texture(tH,t).r*255.;if(e<.6)discard;float h=Z0+(e-1.)/254.*(Z1-Z0)+dz;vec2 q=clamp(t,vec2(.0003),vec2(.9997));vec2 s=vec2(texture(tN,vec2(q.x*.5,q.y)).r,texture(tN,vec2(q.x*.5+.5,q.y)).r)-.50196;s=vec2(s.x*cs.x-s.y*cs.y,s.x*cs.y+s.y*cs.x);
 vec3 b=texture(tC,t).rgb*k.rgb;float gl=texture(tG,t).r;
 if(wt.z>0.){float y=pg.y-SL*h,o=(v1(vec2(pg.x*.16,y*.10))+.5*v1(vec2(pg.x*.5,y*.42))+.25*v1(pg*1.3)-.87)*wt.y*1.5,m=smoothstep(wt.x-wt.y,wt.x+wt.y*.6,y+o)*wt.z;b=mix(b,pow(b,vec3(1.22,1.27,1.32))*.60,m);gl=mix(gl,.5-.5*.42,m);}
 if(wt.w>0.&&h>dz-1.6){vec2 e=.55/vec2(textureSize(tQ,0))*float(textureSize(tQ,0).x)/390.;
#define Q(a,b) texture(tQ,t+e*vec2(a,b)).r
  float A=Q(-1,-1),B=Q(0,-1),C=Q(1,-1),D=Q(-1,0),G=Q(1,0),H=Q(-1,1),I=Q(0,1),J=Q(1,1);s+=vec2(C+2.*G+J-A-2.*D-H,H+2.*I+J-A-2.*B-C)*.105*wt.w;b*=1.-.10*min(1.,wt.w)*(A+B+C+D+G+H+I+J+4.*Q(0,0))/12.;}
 c=vec4(b,1);n=vec4(clamp(s+.50196,0.,1.),gl,k.a);z=vec4(h);gl_FragDepth=clamp(.5-h/1024.,0.,1.);}`);
  const thin = prog(put.vs, V3 + `in vec2 t;flat in float dz;uniform sampler2D tH;uniform float Z0,Z1;out vec4 z;void main(){vec2 e=texture(tH,t).rg*255.;if(e.r<.6)discard;z=vec4(Z0+(e-1.)/254.*(Z1-Z0)+dz,0,1);z.g=-z.g;gl_FragDepth=clamp(.5-z.r/1024.,0.,1.);}`);
  /* 2. the highest point of every small tile, so a ray can jump over empty ground */
  const top = prog(full, V3 + `uniform sampler2D tH;uniform float S,T;out vec4 o;void main(){ivec2 m=textureSize(tH,0)-1,a=ivec2(floor(gl_FragCoord.xy)*T*S)-1,b=ivec2((floor(gl_FragCoord.xy)+1.)*T*S)+1;float v=-1e4;for(int y=a.y;y<=b.y;y++)for(int x=a.x;x<=b.x;x++)v=max(v,texelFetch(tH,clamp(ivec2(x,y),ivec2(0),m),0).r);o=vec4(v);}`);
  /* 3. what every light can reach: kept until a thing moves, and then redone only around that thing */
  const cast = prog(full, V3 + `#define L 8
uniform sampler2D tH,tM,tO,tK,tN;uniform vec2 P;uniform float S,T,ZT,sunB,near,SL;uniform vec3 sunD;uniform vec4 lampP[L];uniform float full[L];layout(location=0) out vec4 a;layout(location=1) out vec4 b;layout(location=2) out vec4 c;
float Z(vec2 p,float l){return textureLod(tH,p/P,l).r;}
float clear(vec2 p,float y,float l){vec2 k=texelFetch(tK,ivec2(p*S),0).rg;return min(y-textureLod(tO,p/P,l).r,max(y-k.r,-k.g-3.-y));}
float open(vec2 p,float h,vec3 d,float far,float pen){float l=max(length(d.xy),1e-4),k=d.z/l,t=.5,m=1.;vec2 u=d.xy/l+1e-5;h+=.15;
 for(int i=0;i<170;i++){float y=h+k*t;if(y-pen*t>ZT||t>far)break;vec2 a=p+u*t;if(a.x<0.||a.y<0.||a.x>P.x||a.y>P.y)break;vec2 c=floor(a/T),e=((c+step(0.,u))*T-a)/u;
  if(y-pen*t>texelFetch(tM,ivec2(c),0).r){t+=min(e.x,e.y)+.02;continue;}float q=clear(a,y,log2(max(1.,t*pen*1.1*S)));m=min(m,.5+.5*q/(pen*t+.10+.16*min(abs(k),1.5)));if(m<=0.)return 0.;t+=q<2.5?.34:.34+.012*t;}
 return m*m*(3.-2.*m);}
void main(){vec2 p=gl_FragCoord.xy/S;float h=Z(p,0.);vec2 e=(texelFetch(tN,ivec2(gl_FragCoord.xy),0).xy-.50196)*2.;float w=sqrt(max(.02,1.-dot(e,e)));p+=.9*vec2(e.x,e.y+SL*w);h+=.9*w;c=vec4(sunB<0.?1.:open(p,h,sunD,1400.,sunB));vec4 A=vec4(0),B=vec4(0);for(int i=0;i<L;i++){if(full[i]<0.){if(i<4)A[i]=1.;else B[i-4]=1.;}if(full[i]<=0.)continue;vec3 d=lampP[i].xyz-vec3(p,h);float D=length(d),k=0.;d/=D;if(full[i]*1e4/(D*D+near)*max(d.z,.1)>.002)k=open(p,h,d,D*length(d.xy),lampP[i].w);if(i<4)A[i]=k;else B[i-4]=k;}a=A;b=B;}`);
  /* 4. light */
  const lit = prog(full, V3 + `#define L 8
uniform sampler2D tC,tN,tH,tA,tB,tS;uniform highp sampler2DArray tI;uniform vec4 air[4],win;uniform vec2 P,v;uniform float crowd,S,ZT,ZB,shade,glowR,near,SL,winB;uniform vec3 sunD,sunC,skyC,softD,softC;uniform vec4 lampP[L];uniform vec3 lampC[L];uniform vec4 globe[L];in vec2 uv;out vec4 o;
float Z(vec2 p,float l){return textureLod(tH,p/P,l).r;}
vec3 lin(vec3 c){return mix(c/12.92,pow((c+.055)/1.055,vec3(2.4)),step(.04045,c));}
float ggx(vec3 n,vec3 l,float r){vec3 h=normalize(l+normalize(vec3(0,-SL,1)));float a=max(.0025,r*r*r*r),d=max(0.,dot(n,h));d=d*d*(a-1.)+1.;return a/(3.1416*d*d)*.25;}
/* what metal sees: a dim room, a wide window on the light's side, a dark strip where the person stands */
uniform vec3 room;vec3 env(vec3 r,float ro){float e=.10+ro*.45,a=dot(r.xy,normalize(softD.xy+1e-4)),k=smoothstep(-.30-e,.10+e,a)*(1.-smoothstep(.62-e,.86+e,a)*.7);return room*(.16+1.05*k)*mix(.35,1.,smoothstep(-.2,.8,r.z));}
/* the bars of a window win.x away, panes win.y by win.z, bars win.w wide: the further off, the softer */
float pane(vec2 p,float h){if(win.x<=0.)return 1.;float l=(win.x-h)/sunD.z,b=winB*l;vec2 q=vec2(p.x,p.y-SL*h)+sunD.xy*l,g=win.yz,d=abs(fract((q-P*.5)/g+.5)-.5)*g;vec2 k=smoothstep(vec2(win.w*.5-b),vec2(win.w*.5+b),d);return k.x*k.y;}
void main(){vec2 s=uv*P,p=s;
 if(dot(v,v)>1e-7){float hi=ZT,lo=ZT;const float N=30.;for(float i=1.;i<=N;i++){lo=mix(ZT,ZB,i/N);if(Z(s-v*lo,0.)>=lo)break;hi=lo;}for(int i=0;i<5;i++){float m=.5*(hi+lo);if(Z(s-v*m,0.)>=m)lo=m;else hi=m;}p=clamp(s-v*lo,vec2(.2),P-.2);}
 vec2 q=p/P;float h=Z(p,0.);vec4 N=texture(tN,q);vec2 e=(N.xy-.50196)*2.;vec3 n=normalize(vec3(e,sqrt(max(.02,1.-dot(e,e))))),c=lin(texture(tC,q).rgb),a=vec3(p,h);float me=step(.5,N.z),ro=max(.12,me>.5?2.*(1.-N.z):1.-2.*N.z);
 float ao=0.;for(int i=2;i<7;i++){float r=exp2(float(i))/S;ao+=clamp((Z(p,float(i)+.5)-h)/(r*1.3+.6),0.,1.)*.30;}ao=exp(-ao*shade);
 vec4 ka=texture(tA,q),kb=texture(tB,q);vec3 E=vec3(0),G=vec3(0),F=mix(vec3(.04),c,me),I0=vec3(0);bool baked=air[0].x>=0.;if(baked){for(int i=0;i<4;i++)if(air[i].x>=0.)I0+=lin(texture(tI,vec3(q,air[i].x)).rgb)*air[i].yzw;I0*=mix(1.,ao,crowd);E=I0;}else E=skyC*ao*(.86+.14*n.z)+softC*ao*max(0.,dot(n,softD));
 if(sunC.r>0.){float w=dot(n,sunD);if(w>0.){float k=texture(tS,q).r*pane(p,h);E+=sunC*w*k;G+=sunC*w*k*ggx(n,sunD,ro)*3.1416;}if(!baked)E+=sunC*max(0.,sunD.z)*.10*(1.25-ao);}
 for(int i=0;i<L;i++){vec3 C=lampC[i];if(C.r+C.g+C.b<=0.)continue;vec3 b=lampP[i].xyz-a;b.y-=SL*b.z;float D=length(b);b/=D;vec3 I=C*1e4/(D*D+near);float w=dot(n,b);if(max(I.r,max(I.g,I.b))*max(w,.1)<.003)continue;float k=i<4?ka[i]:kb[i-4];if(w>0.){E+=I*w*k;G+=I*w*k*ggx(n,b,ro)*3.1416;}E+=I*.10*k*ao;}
 vec3 X=mix(c*E,vec3(0),me)+F*G+me*c*env(reflect(normalize(vec3(p-P*.5,-700.)),n),ro)*(baked?clamp(dot(I0,vec3(.6)),.10,1.2):mix(.45,1.,ao))+(1.-me)*.04*(1.-ro)*softC*smoothstep(.75,.98,dot(reflect(vec3(0,0,-1),n),softD))*3.;
 /* glass globes: milk glass, dark or lit from inside */
 for(int i=0;i<L;i++){float r=globe[i].w;if(r<=0.)continue;vec2 d=(s-v*globe[i].z-globe[i].xy)/r;float f=length(d);if(f<1.){vec3 m=vec3(d,sqrt(max(0.,1.-f*f)));vec3 g=vec3(.80)*(skyC*1.1+softC*max(0.,dot(m,softD)))+lampC[i]*18.*(.55+.45*m.z)+softC*1.4*smoothstep(.9,.985,dot(reflect(vec3(0,0,-1),m),softD));X=mix(X,g,1.-smoothstep(1.-1.6/(r*S),1.,f));}X+=lampC[i]*glowR*exp(-f*f/14.);}
 X=mix(X,(c*1.4+.28)*(.75+.25*n.z),N.w);X=mix(X,1.-exp(-(X-.7)/.3)*.3,step(.7,X));X=clamp(X,0.,1.);X=mix(X*12.92,1.055*pow(max(X,vec3(1e-5)),vec3(1./2.4))-.055,step(.0031308,X));o=vec4(X+(fract(sin(dot(gl_FragCoord.xy,vec2(12.99,78.23)))*43758.5)-.5)/255.,1);}`);
  /* 5. smooth the outline where one thing ends in front of another, and leave every surface sharp */
  const edge = prog(full, V3 + `uniform sampler2D tP,tH;uniform float gap;out vec4 o;
#define F(x,y) texelFetch(tP,clamp(c+ivec2(x,y),ivec2(0),m),0).rgb
#define Y(x,y) texelFetch(tH,clamp(d+ivec2(x,y),ivec2(0),m),0).r
void main(){ivec2 c=ivec2(gl_FragCoord.xy),m=textureSize(tP,0)-1,d=ivec2(c.x,m.y-c.y);vec3 k=F(0,0);float z=Y(0,0);vec4 q=abs(vec4(Y(1,0)+Y(-1,0),Y(0,1)+Y(0,-1),Y(1,1)+Y(-1,-1),Y(1,-1)+Y(-1,1))*.5-z);
 if(max(max(q.x,q.y),max(q.z,q.w))<gap){o=vec4(k,1);return;}
 const vec3 l=vec3(.299,.587,.114);vec2 r=1./vec2(m+1),u=(vec2(c)+.5)*r;float a=dot(F(-1,-1),l),b=dot(F(1,-1),l),e=dot(F(-1,1),l),f=dot(F(1,1),l),g=dot(k,l),lo=min(g,min(min(a,b),min(e,f))),hi=max(g,max(max(a,b),max(e,f)));
 vec2 t=vec2(-((a+b)-(e+f)),(a+e)-(b+f));t=clamp(t/(min(abs(t.x),abs(t.y))+max((a+b+e+f)*.03,.008)),-6.,6.)*r;vec3 A=.5*(texture(tP,u-t/6.).rgb+texture(tP,u+t/6.).rgb),B=A*.5+.25*(texture(tP,u-t*.5).rgb+texture(tP,u+t*.5).rgb);float v=dot(B,l);o=vec4(v<lo||v>hi?A:B,1);}`);
  const tex = (f, a, b, lv = 1, near = false) => { const t = gl.createTexture(); gl.bindTexture(gl.TEXTURE_2D, t); if (f) gl.texStorage2D(gl.TEXTURE_2D, lv, f, a, b); for (const k of [gl.TEXTURE_WRAP_S, gl.TEXTURE_WRAP_T]) gl.texParameteri(gl.TEXTURE_2D, k, gl.CLAMP_TO_EDGE); gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MAG_FILTER, near ? gl.NEAREST : gl.LINEAR); gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MIN_FILTER, near ? gl.NEAREST : lv > 1 ? gl.LINEAR_MIPMAP_LINEAR : gl.LINEAR); return t; };
  const C = tex(gl.RGBA8, w, h), N = tex(gl.RGBA8, w, h), Zt = tex(gl.R16F, w, h, Math.floor(Math.log2(Math.max(w, h))) + 1), M = tex(gl.R16F, tw, th, 1, true), Oz = tex(gl.R16F, w, h, Math.floor(Math.log2(Math.max(w, h))) + 1), Kz = tex(gl.RG16F, w, h, 1, true), Px = tex(gl.RGBA8, w, h), K = [0, 1, 2].map(i => tex(i < 2 ? gl.RGBA8 : gl.R8, w, h)), dep = gl.createRenderbuffer(); gl.bindRenderbuffer(gl.RENDERBUFFER, dep); gl.renderbufferStorage(gl.RENDERBUFFER, gl.DEPTH_COMPONENT24, w, h); const dep2 = gl.createRenderbuffer(); gl.bindRenderbuffer(gl.RENDERBUFFER, dep2); gl.renderbufferStorage(gl.RENDERBUFFER, gl.DEPTH_COMPONENT24, w, h);
  const fbo = ts => { const f = gl.createFramebuffer(); gl.bindFramebuffer(gl.FRAMEBUFFER, f); ts.forEach((t, i) => gl.framebufferTexture2D(gl.FRAMEBUFFER, gl.COLOR_ATTACHMENT0 + i, gl.TEXTURE_2D, t, 0)); gl.drawBuffers(ts.map((_, i) => gl.COLOR_ATTACHMENT0 + i)); return f; }, FG = fbo([C, N, Zt]); gl.framebufferRenderbuffer(gl.FRAMEBUFFER, gl.DEPTH_ATTACHMENT, gl.RENDERBUFFER, dep); if (gl.checkFramebufferStatus(gl.FRAMEBUFFER) !== gl.FRAMEBUFFER_COMPLETE) return null; const FM = fbo([M]), FK = fbo(K), FZ = fbo([Zt]), FO = fbo([Oz]), FP = fbo([Px]), FT = fbo([Kz]); gl.framebufferRenderbuffer(gl.FRAMEBUFFER, gl.DEPTH_ATTACHMENT, gl.RENDERBUFFER, dep2);
  gl.pixelStorei(gl.UNPACK_COLORSPACE_CONVERSION_WEBGL, gl.NONE); gl.pixelStorei(gl.UNPACK_ALIGNMENT, 1); const up = (t, i, grey) => { gl.bindTexture(gl.TEXTURE_2D, t); grey === 3 ? gl.texImage2D(gl.TEXTURE_2D, 0, gl.R8, 1, 1, 0, gl.RED, gl.UNSIGNED_BYTE, i) : grey === 2 ? gl.texImage2D(gl.TEXTURE_2D, 0, gl.RG8, gl.RG, gl.UNSIGNED_BYTE, i) : grey ? gl.texImage2D(gl.TEXTURE_2D, 0, gl.R8, gl.RED, gl.UNSIGNED_BYTE, i) : gl.texImage2D(gl.TEXTURE_2D, 0, gl.RGBA, gl.RGBA, gl.UNSIGNED_BYTE, i); };
  const own = {}; for (const [k, m] of Object.entries(sets)) { const g = await Promise.all([m.col, m.nrm, m.hgt, m.gls].map(async s => { const i = new Image(); i.src = s; await i.decode(); return i; })), t = [tex(), tex(), tex(null, 0, 0, 1, true), tex()]; g.forEach((i, j) => up(t[j], i, j)); own[k] = { m, t, img: g[0] }; }
  /* o.air: pictures of the light that has bounced, [strength, picture] each, all of one size */
  const A = Object.entries(o.air || {}), airs = {}, It = gl.createTexture(); gl.bindTexture(gl.TEXTURE_2D_ARRAY, It); if (A.length) { const p = await Promise.all(A.map(async ([, v]) => { const i = new Image(); i.src = v[1]; await i.decode(); return i; })); gl.texStorage3D(gl.TEXTURE_2D_ARRAY, 1, gl.RGBA8, p[0].width, p[0].height, A.length); p.forEach((i, n) => { gl.texSubImage3D(gl.TEXTURE_2D_ARRAY, 0, 0, 0, n, i.width, i.height, 1, gl.RGBA, gl.UNSIGNED_BYTE, i); airs[A[n][0]] = [n, A[n][1][0]]; }); } else gl.texStorage3D(gl.TEXTURE_2D_ARRAY, 1, gl.RGBA8, 1, 1, 1); for (const k of [gl.TEXTURE_WRAP_S, gl.TEXTURE_WRAP_T]) gl.texParameteri(gl.TEXTURE_2D_ARRAY, k, gl.CLAMP_TO_EDGE); gl.texParameteri(gl.TEXTURE_2D_ARRAY, gl.TEXTURE_MIN_FILTER, gl.LINEAR);
  /* paint('parts', g => { ... }) prints words or stripes on a set's colours, in its own page px, so they take the light like ink */
  const paint = (k, f) => { const i = own[k].img, x = document.createElement('canvas'), g = x.getContext('2d'); x.width = i.width; x.height = i.height; g.drawImage(i, 0, 0); g.scale(i.width / W, i.width / W); f(g); up(own[k].t[0], x); last = ''; old = []; };
  /* press(g => { ... }) sinks lines or words into whatever thing carries press: 0 to 1. Black is flat, white is deepest */
  const Qt = tex(), Qc = document.createElement('canvas'); up(Qt, new Uint8Array([0]), 3); const press = f => { Qc.width = w; Qc.height = h; const g = Qc.getContext('2d'); g.fillStyle = '#000'; g.fillRect(0, 0, w, h); g.scale(S, S); f(g); up(Qt, Qc, 1); last = ''; old = []; };
  const vao = gl.createVertexArray(), buf = gl.createBuffer(); gl.bindVertexArray(vao); gl.bindBuffer(gl.ARRAY_BUFFER, buf); for (let i = 0; i < 4; i++) { gl.enableVertexAttribArray(i); gl.vertexAttribPointer(i, 4, gl.FLOAT, false, 64, i * 16); gl.vertexAttribDivisor(i, 1); } const none = gl.createVertexArray();
  const bind = (P, l) => l.forEach(([k, t], i) => { gl.activeTexture(gl.TEXTURE0 + i); gl.bindTexture(gl.TEXTURE_2D, t); gl.uniform1i(P.u(k), i); }); let SL = o.slant || 0, ZT = 60, ZB = -20, last = '', old = [], dirty = [], kept = '';
  /* things: [{set, r: [x, y, w, h] in the set's own page (left out: all of it), x, y, z, turn, tint, hot, wet: [page y where the damp ends, how soft, 0 to 1]}] */
  function place(things) {
    const key = JSON.stringify(things); if (key === last) return; last = key;
    /* only what changed is drawn again: where a thing was and where it is now */
    const cur = things.map(t => { const r = t.r || [0, 0, W, H], e = t.turn ? (Math.hypot(r[2], r[3]) - Math.min(r[2], r[3])) / 2 : 0, x = t.x ?? 0, y = t.y ?? 0; return [JSON.stringify(t), x - e, y - e, x + r[2] + e, y + r[3] + e, own[t.set].m.Z1 + (t.z || 0)]; }), a = new Set(old.map(c => c[0])), b = new Set(cur.map(c => c[0])), ch = [...cur.filter(c => !a.has(c[0])), ...old.filter(c => !b.has(c[0]))];
    old = cur; dirty.push(...ch); const m = (i, f) => Math[f](...ch.map(c => c[i])), px = [Math.max(0, m(1, 'min') - 2), Math.max(0, m(2, 'min') - 2), Math.min(W, m(3, 'max') + 2), Math.min(H, m(4, 'max') + 2)]; if (!ch.length || px[2] <= px[0] || px[3] <= px[1]) return;
    const cut = (k, g) => { const a = px.map((v, i) => i < 2 ? Math.max(0, Math.floor(v * k) - g) : Math.ceil(v * k) + g); gl.scissor(a[0], a[1], a[2] - a[0], a[3] - a[1]); }; gl.enable(gl.SCISSOR_TEST); cut(S, 0);
    gl.bindFramebuffer(gl.FRAMEBUFFER, FG); gl.viewport(0, 0, w, h); gl.clearBufferfv(gl.COLOR, 0, [.5, .5, .5, 1]); gl.clearBufferfv(gl.COLOR, 1, [.50196, .50196, 0, 0]); gl.clearBufferfv(gl.COLOR, 2, [-60, 0, 0, 1]); gl.clearBufferfv(gl.DEPTH, 0, [1]); gl.enable(gl.DEPTH_TEST); gl.depthFunc(gl.LEQUAL); gl.useProgram(put.p); gl.bindVertexArray(vao); gl.uniform2f(put.u('P'), W, H); gl.uniform2f(put.u('A'), W, H); gl.uniform1f(put.u('SL'), SL); ZT = -1e3; ZB = 1e3;
    const solid = () => { gl.bindFramebuffer(gl.READ_FRAMEBUFFER, FZ); gl.bindFramebuffer(gl.DRAW_FRAMEBUFFER, FO); gl.blitFramebuffer(0, 0, w, h, 0, 0, w, h, gl.COLOR_BUFFER_BIT, gl.NEAREST); gl.bindFramebuffer(gl.FRAMEBUFFER, FT); gl.clearBufferfv(gl.COLOR, 0, [-1e4, -1e4, 0, 1]); gl.clearBufferfv(gl.DEPTH, 0, [1]); gl.bindFramebuffer(gl.FRAMEBUFFER, FG); }; let done = false;
    for (const [k, q] of Object.entries(own).sort((a, b) => (a[1].m.back || 0) - (b[1].m.back || 0))) { if (q.m.back && !done) { solid(); done = true; } const l = things.filter(t => t.set === k); if (!l.length) continue; const d = new Float32Array(l.length * 16); l.forEach((t, i) => { const r = t.r || [0, 0, W, H], z = t.z || 0; const a = t.turn ? x => x : (x, o) => o + Math.round((x - o) * S) / S; d.set([...r, a(t.x ?? 0, r[0]), a(t.y ?? 0, r[1]), z, t.turn || 0, ...(t.tint || [1, 1, 1]), t.hot || 0, ...(t.wet || [0, 0, 0]), t.press || 0], i * 16); ZT = Math.max(ZT, q.m.Z1 + z); ZB = Math.min(ZB, q.m.Z0 + z); }); gl.bindBuffer(gl.ARRAY_BUFFER, buf); gl.bufferData(gl.ARRAY_BUFFER, d, gl.DYNAMIC_DRAW); bind(put, [['tC', q.t[0]], ['tN', q.t[1]], ['tH', q.t[2]], ['tG', q.t[3]], ['tQ', Qt]]); gl.uniform1f(put.u('Z0'), q.m.Z0); gl.uniform1f(put.u('Z1'), q.m.Z1); gl.drawArraysInstanced(gl.TRIANGLE_STRIP, 0, 4, l.length);
      if (q.m.back) { gl.bindFramebuffer(gl.FRAMEBUFFER, FT); gl.useProgram(thin.p); gl.uniform2f(thin.u('P'), W, H); gl.uniform2f(thin.u('A'), W, H); bind(thin, [['tH', q.t[2]]]); gl.uniform1f(thin.u('Z0'), q.m.Z0); gl.uniform1f(thin.u('Z1'), q.m.Z1); gl.disable(gl.DEPTH_TEST); gl.enable(gl.BLEND); gl.blendEquation(gl.MAX); gl.drawArraysInstanced(gl.TRIANGLE_STRIP, 0, 4, l.length); gl.disable(gl.BLEND); gl.enable(gl.DEPTH_TEST); gl.bindFramebuffer(gl.FRAMEBUFFER, FG); gl.useProgram(put.p); } }
    if (!done) solid();
    gl.disable(gl.DEPTH_TEST); gl.bindVertexArray(none); gl.bindFramebuffer(gl.FRAMEBUFFER, FM); gl.viewport(0, 0, tw, th); gl.useProgram(top.p); bind(top, [['tH', Zt]]); gl.uniform1f(top.u('S'), S); gl.uniform1f(top.u('T'), T); cut(1 / T, 1); gl.drawArrays(gl.TRIANGLES, 0, 3); gl.disable(gl.SCISSOR_TEST); gl.activeTexture(gl.TEXTURE0); gl.bindTexture(gl.TEXTURE_2D, Zt); gl.generateMipmap(gl.TEXTURE_2D); gl.bindTexture(gl.TEXTURE_2D, Oz); gl.generateMipmap(gl.TEXTURE_2D);
  }
  const nrm = a => { const l = Math.hypot(...a) || 1; return a.map(x => x / l); };
  /* light: {sun: {to, c, blur, window: {far, pane: [w, h], bar, soft}}, air: [[name, [r, g, b]]], sky, soft: {to, c}, room, lamps: [{at: [x, y, z], c, on: 0 to 1 or [r, g, b], blur, globe, shadow}], near, glow, shade, lean: [x, y]} */
  function light(s) {
    const l = s.lamps || [], real = nrm(s.sun?.to || [0, 0, 1]), to = [real[0], real[1] + SL * real[2], real[2]], sig = JSON.stringify([to, s.sun?.blur, s.near, l.map(x => x.shadow === false || [x.at, x.blur, x.c])]);
    if (sig !== kept || dirty.length) {
      /* the shadows to redo: each changed box, and where every light throws it */
      let q = [0, 0, W, H]; if (sig === kept) { q = [W, H, 0, 0]; const add = (x, y, e) => q = [Math.min(q[0], x - e), Math.min(q[1], y - e), Math.max(q[2], x + e), Math.max(q[3], y + e)];
        for (const [, x0, y0, x1, y1, z] of dirty) for (const [x, y] of [[x0, y0], [x1, y0], [x0, y1], [x1, y1]]) { const u = z - ZB; add(x, y, 6); if (s.sun) add(x - to[0] / to[2] * u, y - to[1] / to[2] * u, 6 + u / to[2] * .05); for (const { at, shadow } of l) { if (shadow === false) continue; const k = at[2] - z > 1 ? u / (at[2] - z) : 99; add(x + (x - at[0]) * k, y + (y - at[1]) * k, 6 + u * .2); } } }
      kept = sig; dirty = [];
      const [x0, y0] = [q[0], q[1]].map(v => Math.max(0, Math.floor(v * S))), x1 = Math.min(w, Math.ceil(q[2] * S)), y1 = Math.min(h, Math.ceil(q[3] * S)), g = (k, ...a) => gl['uniform' + a.length + 'f'](cast.u(k), ...a);
      gl.bindFramebuffer(gl.FRAMEBUFFER, FK); gl.viewport(0, 0, w, h); gl.enable(gl.SCISSOR_TEST); gl.scissor(x0, y0, Math.max(0, x1 - x0), Math.max(0, y1 - y0)); gl.bindVertexArray(none); gl.useProgram(cast.p); bind(cast, [['tH', Zt], ['tM', M], ['tO', Oz], ['tK', Kz], ['tN', N]]); g('SL', SL); g('P', W, H); g('S', S); g('T', T); g('ZT', ZT); g('sunB', s.sun ? s.sun.blur ?? .016 : -1); g('near', s.near ?? 120); g('sunD', ...to); const a = new Float32Array(32), b = new Float32Array(8); l.slice(0, 8).forEach((x, i) => { a.set([...x.at, x.blur ?? .03], i * 4); b[i] = x.shadow === false ? -1 : Math.max(...x.c); }); gl.uniform4fv(cast.u('lampP'), a); gl.uniform1fv(cast.u('full'), b); gl.drawArrays(gl.TRIANGLES, 0, 3); gl.disable(gl.SCISSOR_TEST);
    }
    gl.bindFramebuffer(gl.FRAMEBUFFER, FP); gl.viewport(0, 0, w, h); gl.bindVertexArray(none); gl.useProgram(lit.p); bind(lit, [['tC', C], ['tN', N], ['tH', Zt], ['tA', K[0]], ['tB', K[1]], ['tS', K[2]]]); gl.activeTexture(gl.TEXTURE6); gl.bindTexture(gl.TEXTURE_2D_ARRAY, It); gl.uniform1i(lit.u('tI'), 6); const ai = new Float32Array(16).fill(-1); (s.air || []).filter(([k]) => airs[k]).slice(0, 4).forEach(([k, c], i) => ai.set([airs[k][0], ...c.map(v => v * airs[k][1])], i * 4)); gl.uniform4fv(lit.u('air'), ai); const f = (k, ...a) => gl['uniform' + a.length + 'f'](lit.u(k), ...a), pad = (g, n) => { const a = new Float32Array(8 * n); l.slice(0, 8).forEach((x, i) => a.set(g(x), i * n)); return a; };
    f('P', W, H); f('S', S); f('SL', SL); const wi = s.sun?.window; f('win', ...(wi ? [wi.far, ...wi.pane, wi.bar] : [0, 1, 1, 0])); f('winB', wi?.soft ?? .006); f('ZT', ZT); f('ZB', ZB); f('v', ...(s.lean || [0, 0])); f('sunD', ...nrm(s.sun?.to || [0, 0, 1])); f('sunC', ...(s.sun?.c || [0, 0, 0])); f('skyC', ...s.sky); f('softD', ...nrm(s.soft?.to || [-.3, -.4, .9])); f('softC', ...(s.soft?.c || [0, 0, 0])); f('room', ...(s.room || s.sky.map(x => x * 2))); f('shade', s.shade ?? 1); f('crowd', o.crowd ?? 0); f('glowR', s.glow ?? 0); f('near', s.near ?? 120);
    gl.uniform4fv(lit.u('lampP'), pad(x => [...x.at, x.blur ?? .03], 4)); gl.uniform3fv(lit.u('lampC'), pad(x => x.c.map((v, i) => v * (x.on?.[i] ?? x.on ?? 1)), 3)); gl.uniform4fv(lit.u('globe'), pad(x => [...x.at.slice(0, 2), x.at[2] + 2, x.globe || 0], 4)); gl.drawArrays(gl.TRIANGLES, 0, 3); gl.bindFramebuffer(gl.FRAMEBUFFER, null); gl.useProgram(edge.p); bind(edge, [['tP', Px], ['tH', Zt]]); gl.uniform1f(edge.u('gap'), 1.2 / S); gl.drawArrays(gl.TRIANGLES, 0, 3); return gl;
  }
  /* how bright the lit picture is behind some words (0 to 1, linear), so the page can pick dark or light ink. Call it right after light() */
  const look = (x, y, a, b) => { const X = Math.round(x * S), Y = Math.round(y * S), m = Math.round(a * S), n = Math.round(b * S), d = new Uint8Array(m * n * 4); gl.readPixels(X, h - Y - n, m, n, gl.RGBA, gl.UNSIGNED_BYTE, d); let t = 0; for (let i = 0; i < d.length; i += 4) t += .2126 * (d[i] / 255) ** 2.2 + .7152 * (d[i + 1] / 255) ** 2.2 + .0722 * (d[i + 2] / 255) ** 2.2; return t / (m * n); };
  return { place, light, look, paint, press };
}
```

## Values that held

| Scene | Sun `to`, `c`, `blur` | `sky` | The rest |
|---|---|---|---|
| Counter, low sun | `[-1, 0, .42]`, `[1.62, 1.42, 1.16]`, .005 | `[.30, .325, .375]` | `room [1, .96, .9]`, `soft` c .1, `shade` .8 |
| Shelf, afternoon | `[-.62, -.5, .62]`, `[1.78, 1.46, 1.08]`, .02 | `[.30, .33, .39]` | `room [.95, .88, .8]`, `soft` c .12, `shade` 1.1 |
| Marble wall and cabinet, 7:00 to 17:45 | worked out for the date, `[1.62, 1.49, 1.30]` at noon to `[1.4, 1.0, .65]` at the edges of the day, .017 | `air` sky .68 at noon, .85 at the edges | `window` as above, `room [1.25, 1.18, 1.05]` |
| House, dusk, lamps | `[-.5, -.32, .95]`, `[.19, .225, .30]`, .03 | `[.125, .143, .185]` | walls 44 high, lamps at 36 with `c [.52, .375, .215]`, `blur` .1, `near` 700, `globe` 7, `glow` .05 |

- **A shadow as a measure.** With the sun flat along the row, a stack h high
  throws h x `to` x / `to` z. The scale is shared by all rows, and when the
  largest amount outgrows the page, all of them shrink together.
- **Relief is what weighs.** The slope map is most of the file. A counter with paper's grain
  took 905 KB, honed smooth 18 KB, and it looked better.
- **Two faces at one height turn black.** Floors, walls and boards that meet
  overlap by a px and differ by .05 in height.
- **Take a part's box 1 to 2px outside it.** The empty rim is cut away. Only
  things that stand edge to edge, like books, are taken .3px inside, or a dark dotted
  line runs between them.
- **Seen from the front**, like a shelf or a kiln, the page is the upright plane
  and z comes towards the person. A board is a strip of its top above a strip of
  its front edge, one `field()`; round things stand on it with `standing()`.
  With `view()` it is a real board, and 94px deep holds.
- **A mesh must not line up with the pixels.** A wall made with `field()` in steps
  of .5 from a whole number let light through its joints and showed grey
  dashes. Start its grid at .07.
- **Light walls leak on purpose.** A window sill lower than the lamp lets its
  light out onto the ground; it is the cheapest proof that the light is real.

## Check on the page

Besides the list in `physical.md`:

- Every state of the light, brightest, darkest and one lamp alone, for contrast
  behind each word. In the house four of the five room names had to move.
- Move something, then compare with a fresh load of the same state: the same picture.
- Block WebGL2 once and use the page.
