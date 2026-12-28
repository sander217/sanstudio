# Physical, rendered

Read this only when Gate 3 builds a Physical screen and Blender is installed
(`blender --version` answers, or `/Applications/Blender.app` or its Windows and
Linux counterpart exists). The
scene is built once in Blender, lit once per state, and saved as pictures. The
page shows the picture for the state it is in and lays live text and controls
over it. This is where the fine finish comes from: real thickness, real fibre,
light that bounces. The live kit in `physical.md` cannot reach it.

Take the method, not the look: ground, objects and colours come from the session's
own situation.

## Order of work

1. **Data first, in page pixels.** Outlines, routes and heights come from the
   same numbers the page prints. Save what the page needs (positions, texts,
   whether a point is in the sun) from the same script as JSON.
2. **One frame, small and quick**, at 2x and 48 samples, about 10 seconds on a
   laptop. Crop three places at 3x: an edge, a line, an object. Put them beside
   the person's reference, or a photo of that material when there is none, and
   fix the worst one. Expect four to six rounds.
3. **Place the words** on that one frame before rendering the rest. Where a word
   lands, multiply the relief of lines by a box that fades to 0 over 34px.
4. **All states** at the real pixel size, in the background, the opening state
   first. A phone screen at 3x took 16 seconds a picture on a laptop GPU. One
   Blender at a time: two at once crashed it.
   `shot` saves WebP at quality 82, about 250 to 350 KB each.

Render only the states someone can reach. A slider over a day needs one
picture for each step it can stop at; a switch needs two. What moves within a
state (a pressed tag, a pin) is a second small picture of that corner in the
same light (`crop` in `shot`), not a CSS shadow.

**When an amount can be anything** (a row of coins, a level, a stack), do not cut
the thing out and paste it. Three whole pictures of that strip in the same light
show every amount:

- the strip empty, the strip full, and the strip at one amount in between;
- draw the empty one, then the full one clipped just before the last four
  pieces, then from the third picture those four pieces with their shadow and a
  little empty strip after them, moved to the end;
- a cut falls between two pieces, on a whole device pixel. The empty strip after
  the shadow fades out over its last 8 to 16px, because the pieces still dim it
  a little further than the eye sees;
- a row that does not start at the wall takes its first four pieces from the
  third picture too, and a row of eight or fewer is a picture of its own.

It needs an even light and an even ground along the strip: no window bars, no
lamp pool, no large grain. One test build pasted cut-out coins under a window
shadow, and every edge of every paste showed. The price is a calmer night, so
let the lamp fall where nothing moves.

## The parts

Everything is in page pixels: x right, y down, z up towards the person. An
outline is an n x 2 array of points, closed by itself, in either direction. A map
is an array of `hh` x `ww`, four values to a page pixel, margin included; `xx`
and `yy` hold the page position of each value. Colours written as hex are what
you see; `lin()` turns one into what a map and a light need.

```python
# blender -b -P scene.py -- out/ 2 48      (folder, pixels per page pixel, samples)
import bpy, sys, math, numpy as np
from mathutils import Vector
from mathutils.geometry import delaunay_2d_cdt
OUT, SC, SPP = (sys.argv[sys.argv.index('--') + 1:] + ['out/', '2', '48'])[:3]; SC, SPP = float(SC), int(SPP)
W, H, U, M, K = 390, 844, .01, 24, 4                    # page size, scene unit, margin, map detail per pixel
rng = np.random.default_rng(7); hh, ww = (H + 2 * M) * K, (W + 2 * M) * K
yy, xx = np.meshgrid(np.arange(hh) / K - M, np.arange(ww) / K - M, indexing='ij')
bpy.ops.wm.read_factory_settings(use_empty=True); S = bpy.context.scene; link = S.collection.objects.link
lin = lambda h: np.array([(lambda v: v / 12.92 if v <= .04045 else ((v + .055) / 1.055) ** 2.4)(int(h[i:i + 2], 16) / 255) for i in (1, 3, 5)], np.float32)
fy, fx = np.meshgrid(np.fft.fftfreq(hh, 1 / K), np.fft.rfftfreq(ww, 1 / K), indexing='ij')

def noise(lo, hi, seed, beta=1., angle=None, stretch=1.):
    """a map of grain between two sizes in px, mean 0, spread 1. beta: 0 even, 1.5 soft hills. angle in degrees and stretch draw it out that way: lo and hi are its length along the grain, stretch times finer across (slate, wood, brushed metal)"""
    a, b = fx, fy
    if angle is not None: c, s = math.cos(math.radians(angle)), math.sin(math.radians(angle)); a, b = fx * c + fy * s, (fy * c - fx * s) / stretch
    f = np.hypot(a, b) + 1e-9; n = np.fft.irfft2(np.fft.rfft2(np.random.default_rng(seed).standard_normal((hh, ww))) * f ** -beta * np.exp(-(f * lo) ** 4) * (1 - np.exp(-(f * hi) ** 4)), s=(hh, ww))
    return ((n - n.mean()) / n.std()).astype(np.float32)

def plain(color, rough=.8, metal=0., coat=0.):
    """one colour (hex) without grain; coat 1 is lacquer"""
    m = bpy.data.materials.new('m'); m.use_nodes = True; b = m.node_tree.nodes['Principled BSDF'].inputs
    b['Base Color'].default_value = (*lin(color), 1); b['Roughness'].default_value = rough; b['Metallic'].default_value = metal; b['Coat Weight'].default_value = coat; return m

def mapped(color, relief, rough=.93, metal=0., coat=0.):
    """a colour map (hh, ww, 3, through lin) and a relief map (px) laid over everything from above; the rest as in plain"""
    m = plain('#FFFFFF', rough, metal, coat); n, l = m.node_tree.nodes, m.node_tree.links; b = n['Principled BSDF']; b.inputs['Specular IOR Level'].default_value = .25
    g, v = n.new('ShaderNodeNewGeometry'), n.new('ShaderNodeMapping'); v.inputs['Scale'].default_value = (1 / ((W + 2 * M) * U), 1 / ((H + 2 * M) * U), 1); v.inputs['Location'].default_value = (M / (W + 2 * M), 1 - M / (H + 2 * M), 0); l.new(g.outputs['Position'], v.inputs[0]); t = []
    for a in (color, np.repeat(relief[..., None] + 4, 3, 2)):
        im = bpy.data.images.new('i', ww, hh, float_buffer=True, is_data=True); q = np.ones((hh, ww, 4), np.float32); q[..., :3] = a; im.pixels.foreach_set(q[::-1].ravel()); im.update()
        x = n.new('ShaderNodeTexImage'); x.image = im; x.interpolation = 'Cubic'; l.new(v.outputs[0], x.inputs[0]); t.append(x)
    u = n.new('ShaderNodeBump'); u.inputs['Strength'].default_value = 1; u.inputs['Distance'].default_value = U; l.new(t[1].outputs[0], u.inputs['Height']); l.new(u.outputs[0], b.inputs['Normal']); l.new(t[0].outputs[0], b.inputs['Base Color']); return m

def inside(p, q):
    x, y = p[:, :1], p[:, 1:2]; a, b = q[None], np.roll(q, -1, 0)[None]; c = (a[..., 1] > y) != (b[..., 1] > y)
    return np.sum(c & (x < (b[..., 0] - a[..., 0]) * (y - a[..., 1]) / (b[..., 1] - a[..., 1] + 1e-12) + a[..., 0]), 1) % 2 == 1

def outward(q): t = np.roll(q, -1, 0) - np.roll(q, 1, 0); return np.c_[t[:, 1], -t[:, 0]] / (np.linalg.norm(t, axis=1)[:, None] + 1e-9)
def ccw(q): return q if np.sum(q[:, 0] * np.roll(q[:, 1], -1) - np.roll(q[:, 0], -1) * q[:, 1]) > 0 else q[::-1]

def torn(q, inset=1.1, rough=.6, step=.5):
    """the same outline, pulled in by inset px and torn by rough px: use it one ply lower, in a lighter paper, to show a core"""
    q = ccw(q); d = np.r_[0, np.cumsum(np.hypot(*np.diff(np.r_[q, q[:1]], axis=0).T))]; u = np.arange(0, d[-1], step); q = np.c_[np.interp(u, d, np.r_[q[:, 0], q[0, 0]]), np.interp(u, d, np.r_[q[:, 1], q[0, 1]])]
    f = lambda w: (lambda r: r / r.std())(np.convolve(np.pad(rng.standard_normal(len(q)), w, 'wrap'), np.hanning(2 * w + 1), 'same')[w:-w]); return q - outward(q) * np.clip(inset + rough * (.6 * f(4) + .7 * f(30)), .1, 9)[:, None]

def sheet(loops, z0, z1, mat, bevel=.4):
    """a sheet from height z0 up to z1 with a lip of bevel px; loops inside the first one are holes"""
    pv, faces, inn, vs, fs = [], [], [], [], []
    for i, q in enumerate(loops):
        q = np.asarray(q, float); q = ccw(q[np.hypot(*(q - np.roll(q, 1, 0)).T) > .05]); s = 1 - 2 * (sum(inside(q[:1], np.asarray(o, float))[0] for j, o in enumerate(loops) if j != i) % 2); a = q - outward(q) * bevel * s; n, o = len(q), len(vs)
        faces.append(list(range(len(pv), len(pv) + n))); pv += a.tolist(); inn.append(a); vs += [(x * U, -y * U, z * U) for r, z in ((a, z1), (q, z1 - bevel), (q, z0)) for x, y in r]
        fs += [(o + r * n + k, o + r * n + (k + 1) % n, o + (r + 1) * n + (k + 1) % n, o + (r + 1) * n + k)[::s] for r in (0, 1) for k in range(n)]
    V, _, F, *_ = delaunay_2d_cdt([Vector(v) for v in pv], [], faces, 1, 1e-6); V = np.array([v[:] for v in V]); c = np.array([V[list(f)].mean(0) for f in F]); k = sum(inside(c, a).astype(int) for a in inn); o = len(vs)
    vs += [(x * U, -y * U, z1 * U) for x, y in V]; fs += [tuple(o + i for i in reversed(f)) for f, h in zip(F, k) if h % 2]; me = bpy.data.meshes.new('s'); me.from_pydata(vs, [], fs); me.materials.append(mat); link(bpy.data.objects.new('s', me))

def tube(lines, r, mat, res=3):
    """wires of radius r px along n x 3 paths"""
    c = bpy.data.curves.new('t', 'CURVE'); c.dimensions = '3D'; c.bevel_depth = r * U; c.bevel_resolution = res; c.use_fill_caps = True; c.materials.append(mat)
    for p in lines: s = c.splines.new('POLY'); s.points.add(len(p) - 1); s.points.foreach_set('co', (np.c_[p, np.ones(len(p)) / U] * [U, -U, U, U]).ravel())
    link(bpy.data.objects.new('t', c))

def cord(path, z, r, pitch, mat, fuzz=.8):
    """three plies laid round each other: path n x 2, z one height or one per point, one turn every pitch px, fuzz loose fibres per px"""
    path = np.asarray(path, float); d = np.r_[0, np.cumsum(np.hypot(*np.diff(path, axis=0).T))]; u = np.arange(0, d[-1], .3); p = np.c_[np.interp(u, d, path[:, 0]), np.interp(u, d, path[:, 1])]; z = np.interp(u, d, np.broadcast_to(z, len(path))); t = np.gradient(p, axis=0); t /= np.linalg.norm(t, axis=1)[:, None]; n = np.c_[-t[:, 1], t[:, 0]]
    tube([np.c_[p + n * (np.cos(a) * r * .52)[:, None], z + np.sin(a) * r * .52] for a in (u / pitch * 2 * np.pi + k * 2.0944 for k in range(3))], r * .56, mat); e = np.linspace(0, 1, 5)[:, None]; hair = []
    for i in rng.integers(4, len(u) - 4, int(d[-1] * fuzz)): s = rng.choice([-1, 1]); v = np.r_[n[i] * s * rng.uniform(.2, .9) + t[i] * rng.uniform(-1, 1), rng.uniform(-.2, .5)]; hair.append(np.r_[p[i] + n[i] * s * r * .8, z[i]] + v * rng.uniform(1, 2.6) * e + rng.normal(0, .5, 3) * e * e)
    tube(hair, .055, mat, 0)

def crumbs(pos, size, mat):
    """loose grains: pos is n x 3, size is n radii in px"""
    bpy.ops.mesh.primitive_ico_sphere_add(subdivisions=1, radius=1); o = bpy.context.object; v = np.array([p.co[:] for p in o.data.vertices]); f = np.array([p.vertices[:] for p in o.data.polygons]); bpy.data.objects.remove(o); n = len(pos)
    v = v[None] * (1 + rng.uniform(-.32, .32, (n, len(v), 1))) * rng.uniform(.65, 1.25, (n, 1, 3)) * np.asarray(size)[:, None, None] + np.asarray(pos)[:, None]; f = (f[None, :, ::-1] + (np.arange(n) * v.shape[1])[:, None, None]).reshape(-1, 3); me = bpy.data.meshes.new('g'); me.from_pydata((v.reshape(-1, 3) * [U, -U, U]).tolist(), [], f.tolist()); me.materials.append(mat); link(bpy.data.objects.new('g', me))

def bead(x, y, z, r, mat, flat=1.): bpy.ops.mesh.primitive_uv_sphere_add(segments=48, ring_count=24, radius=r * U, location=(x * U, -y * U, z * U)); o = bpy.context.object; o.scale.z = flat; o.data.materials.append(mat); bpy.ops.object.shade_smooth()
def eyelet(x, y, z, R, r, mat): bpy.ops.mesh.primitive_torus_add(major_radius=R * U, minor_radius=r * U, major_segments=64, minor_segments=16, location=(x * U, -y * U, z * U)); o = bpy.context.object; o.scale.z = .6; o.data.materials.append(mat); bpy.ops.object.shade_smooth()

def disc(x, y, z, r, t, mat, axis='z', wobble=0.):
    """a coin, lid or washer, t thick, its centre at x, y, z; axis: which way it faces"""
    w = rng.normal(0, wobble, 2); bpy.ops.mesh.primitive_cylinder_add(vertices=96, radius=r * U, depth=t * U, location=(x * U, -y * U, z * U), rotation={'z': (w[0], w[1], 0), 'x': (0, math.pi / 2 + w[0], w[1]), 'y': (math.pi / 2 + w[0], 0, w[1])}[axis])
    o = bpy.context.object; b = o.modifiers.new('b', 'BEVEL'); b.width = min(.45, t / 5) * U; b.segments = 2; o.data.materials.append(mat); return o

def lamp(x, y, z, at, power, size, rgb=(1, .97, .93)):
    """a square of light, size px across, aimed at a point of the page; returns it so a state can remove or dim it"""
    l = bpy.data.lights.new('l', 'AREA'); l.size = size * U; l.energy = power; l.color = rgb; o = bpy.data.objects.new('l', l); o.location = (x * U, -y * U, z * U); o.rotation_euler = (o.location - Vector((at[0] * U, -at[1] * U, 0))).to_track_quat('Z', 'Y').to_euler(); link(o); return o

cam = bpy.data.objects.new('c', bpy.data.cameras.new('c')); cam.data.type = 'ORTHO'; cam.data.ortho_scale = max(W, H) * U; cam.location = (W * U / 2, -H * U / 2, 20); link(cam); S.camera = cam
S.world = bpy.data.worlds.new('w'); S.world.use_nodes = True; sky = S.world.node_tree.nodes['Background'].inputs; sun = bpy.data.objects.new('sun', bpy.data.lights.new('sun', 'SUN')); link(sun)
S.render.engine = 'CYCLES'; C = S.cycles; P = bpy.context.preferences.addons['cycles'].preferences
for kind in ('METAL', 'OPTIX', 'CUDA', 'HIP', 'ONEAPI'):
    try: P.compute_device_type = kind; P.get_devices(); C.device = 'GPU'; break
    except TypeError: pass
for d in P.devices: d.use = d.type != 'CPU'
C.samples = SPP; C.use_denoising = True; C.denoiser = 'OPENIMAGEDENOISE'; C.max_bounces = 5; S.render.use_persistent_data = True; S.render.resolution_x, S.render.resolution_y = round(W * SC), round(H * SC); S.view_settings.view_transform = 'Standard'; S.render.image_settings.file_format = 'WEBP'; S.render.image_settings.quality = 82

def shot(name, toward, sun_rgb=(1, .965, .9), power=2.4, sky_rgb=(.8, .88, 1), fill=.6, blur=1.6, crop=None):
    """one picture. toward: page direction to the light, x right, y down, z up. power: the sun. fill: the sky. blur: the sun's size in degrees. crop: x, y, w, h on the page"""
    sun.rotation_euler = Vector((toward[0], -toward[1], toward[2])).to_track_quat('Z', 'Y').to_euler(); sun.data.color = sun_rgb; sun.data.energy = power; sun.data.angle = math.radians(blur); sky[0].default_value = (*sky_rgb, 1); sky[1].default_value = fill; S.render.filepath = bpy.path.abspath(OUT + name + '.webp')
    R = S.render; R.use_border = R.use_crop_to_border = crop is not None; x, y, w, h = crop or (0, 0, W, H); R.border_min_x, R.border_max_x, R.border_min_y, R.border_max_y = x / W, (x + w) / W, 1 - (y + h) / H, 1 - y / H; bpy.ops.render.render(write_still=True)
```

A small scene to test the parts with, a till drawer. Build your own in its place:

```python
box = lambda a, b, c, d: np.array([[a, b], [c, b], [c, d], [a, d]], float)
f1, f4, grain, pore = noise(1, 4, 3, .5), noise(40, 200, 6, 1.4), noise(2, 60, 9, 1.2, 0, 60), noise(.7, 3, 10, .4, 0, 40)
col = np.repeat((np.clip(1 + .17 * grain - .10 * np.clip(pore - 1.1, 0, 2) + .05 * f4, .35, 1.7))[..., None], 3, 2) * lin('#6A4A35'); walnut = mapped(col, .05 * grain - .16 * np.clip(pore - 1.1, 0, 2) + .14 * f4)
paper = mapped(np.ones((hh, ww, 3)) * lin('#EDEBE4') * (1 + .012 * f1[..., None]), .02 * f1 + .16 * f4); felt = plain('#39434A', 1.); brass, steel, blue = plain('#B98A45', .3, 1.), plain('#B9BCC0', .28, 1.), plain('#2F4F7F', .75)
tray = [box(24, y, 366, y + h) for y, h in ((150, 52), (250, 40), (330, 40))]; sheet([box(-M, -M, W + M, H + M)] + tray, -30, 0, walnut, 1.2); sheet([box(10, 130, 380, 390)], -24, -13, felt)
for i in range(62): disc(28 + 3.6 * i, 176 + rng.normal(0, .35), 9 + rng.normal(0, .3), 22, 3.3, brass, 'x', .012)
for i in range(14): disc(228 + 3.2 * i, 270 + rng.normal(0, .3), 3, 16, 2.9, steel, 'x', .012)
u = np.linspace(0, 1, 160); slip = np.r_[[[40, 440], [210, 446]], np.c_[204 - 172 * u, 640 + 5 * u]]; sheet([torn(slip, .1, .25)], .4, 1.6, paper, .2); disc(124, 456, 3.2, 6, 1.4, brass); disc(124, 456, 4.6, 2.2, 1.6, steel)
sheet([box(226, 470, 366, 540), np.array([[244 + 4 * math.cos(t), 505 + 4 * math.sin(t)] for t in np.linspace(0, 6.28, 40)[:-1]])], 1.2, 5, paper, .5); eyelet(244, 505, 5.2, 5.2, 1.5, brass); cord(np.c_[414 - 170 * u, 560 - 55 * u - 34 * np.sin(3.1 * u)], np.interp(u, [0, .12, .24, .94, 1], [2.6, 2.6, 8, 8, -1]), 1.4, 5.5, blue)
lamp(-120, -140, 520, (220, 460), 110, 500)
day = dict(toward=(-.6, -.5, .6), power=2., fill=.46); shot('day', **day); shot('corner', crop=(218, 460, 156, 90), **day)          # a corner in the very light of its page
lamp(300, 60, 150, (190, 220), 40, 10, (1, .8, .56)); shot('closing', (.8, -.2, .2), power=0, sky_rgb=(.6, .67, .82), fill=.4)
```

**Stacked layers** need the colour map and the cuts to come from one outline, or
the colour slides off the edge. Keep the outline as a function, cut with it and
colour with it:

```python
R = lambda a: 100 + 9 * np.sin(3 * a) + 5 * np.sin(7 * a + 1)                          # radius at each angle, or any level line of your data
a = np.linspace(0, 2 * math.pi, 600)[:-1]; ring = lambda t: np.c_[195 + R(a) * t * np.cos(a), 300 + R(a) * t * np.sin(a)]          # what sheet() cuts
level = np.hypot(xx - 195, yy - 300) / R(np.arctan2(yy - 300, xx - 195)); which = (level < 1).astype(int) + (level < .7)          # what mapped() colours
```

## Values that held

These are the hike's, sheets of paper and stone on a phone:

| What | Value |
|---|---|
| Layers | 6 sheets, 7px each; a paper tag 4px thick |
| Pressed line | about 1px across in all, .85px deep on paper, half that on stone; faded out over 34px before words |
| Ground | relief under .03px at small sizes, .1 to .2px at 40px and up |
| Lip of a sheet | bevel .35 to .5px |
| Torn core under a cut | two plies, 1.1 and 1.7px in, lighter than the sheet |
| Cord | radius 1.6px, one turn every 6.5px |
| Nail head, moving pin | radius 3px and 5px |
| Day | `power` 2, `fill` .46 and one soft lamp 500px wide, 520px up, off one corner. It stands in for the room: it has no edge of its own and throws no second shadow |
| Before sunrise | `power` 0, `fill` .52 in a greyed blue `(.6, .67, .82)`, one small warm lamp where the person is; at .36 the 13px text fell to 4.1:1 |

On another material the numbers move. Enamel and metal want a tenth of the
paper's relief (.03px), or they turn to plaster. Metal is dead under an even sky:
the soft lamp gives it something to mirror. A lamp over a glossy ground shows as
a white disc, so it stands outside the page.

A black-brown layer needs more light than it seems: below `#3E3935` its grain is
lost. Keep the power up as the sun gets low, or evening turns to fog.

## The page

- One `canvas` or `img` the size of the screen; load the neighbours of the
  current state ahead, and show the newest one asked for.
- Text sits over it with `mix-blend-mode: multiply`, so it takes the paper's
  shade like print. White text on dark layers without it.
- A leader is one thin SVG line, ink on paper and white from the point where it
  crosses onto dark ground.
- A figure pressed or cut into the material is in the page as text too, in a
  transparent colour, for screen readers and for the next line.
- If a picture fails to load, the page keeps the ground colour, all text and all
  controls.
