# Physical, down to the detail

Read this after `physical-light.md` when things stand on a shelf, in a niche or
against a wall, or when the scene has wood, stone, brass or things made by hand.
Detail is what the person judges first: a kiln with clean, even pots got 60 out
of 100, and the same idea in a real place, with a fault or two on every pot, is
what this file makes.

## What makes a thing real

Go down this list for each thing and write its two or three into the call that
builds it. More than three is a prop shop.

- **How it was made.** Finger ridges that climb unevenly, a seam where two
  halves met, a foot trimmed with a blade, a rim that is not level, a body that
  leans a degree, glaze that ran further in one place, screws whose slots
  stopped at different angles.
- **What happened to it.** A dent from a thumb, a chip in the lip, a worn edge,
  a dark ring where something wet stood, dust on faces that look up and nowhere
  else.
- **That it stands here.** Its shadow falls on its neighbour and climbs the wall
  behind, light reaches only part of it, colour from the shelf comes back on its
  underside, a card or a tool beside it belongs to the same work.
- **The material goes through.** Grain, veins and grit are worked out from the
  place inside the block, so a cut edge carries them on. A picture wrapped round
  a box stops at the corner, and the eye finds that corner.
- **No two alike.** A different outline first, then a different hand (`seed`),
  clay and faults. The same outline in another size is a copy.
- **The kind before the wear.** One kind is made in several ways, and that is
  the first thing to tell apart. Books: leather with raised bands and gilding,
  cloth, cloth in a paper jacket, paperback, thread-sewn. Each wears in its own
  way: leather cracks and peels, cloth goes pale and frays at the joints, a jacket
  creases, chips and slips to show the cloth, a paperback's spine breaks white.
- **What is printed wears with it.** A title, a stamp or gilding is part of
  the material in the model, so a crease cuts through it and rubbing takes it
  off. Words laid on by the page stay brand new and give the thing away.
- **Big enough to see.** At page size a crease needs .4 to 1px of height, a band
  about 1.7; .05 is nothing. Give the size of a grain in page px: one unit off
  turned dried water into gravel.
- **Dark where they touch.** Things that stand or lie close need a dark line
  between them: `crowd: 1` in `stage()`.

How many of these a screen may carry is settled in `physical.md`, under "How far
they may differ".

Look at a real photo of such a place before the first render and beside every
crop after it. What a photo of a shelf teaches: most of it is in shade, the
shadows are deep and a little cool, shelves are thicker than you draw them, and
things are grouped unevenly and overlap.

## The parts

Add this below the maps in `scene.py`.

```python
import random
pi = math.pi
class E:
    """a value in a node tree that can be calculated with"""
    nt = None
    def __init__(s, k): s.k = k
    def m(op, *v):
        n = E.nt.nodes.new('ShaderNodeMath'); n.operation = op
        for i, x in enumerate(v): E.put(x, n.inputs[i])
        return E(n.outputs[0])
    def put(x, k):
        if isinstance(x, E): E.nt.links.new(x.k, k)
        else: k.default_value = x
    def __add__(s, o): return E.m('ADD', s, o)
    def __radd__(s, o): return E.m('ADD', s, o)
    def __sub__(s, o): return E.m('SUBTRACT', s, o)
    def __rsub__(s, o): return E.m('SUBTRACT', o, s)
    def __mul__(s, o): return E.m('MULTIPLY', s, o)
    def __rmul__(s, o): return E.m('MULTIPLY', s, o)
    def __truediv__(s, o): return E.m('DIVIDE', s, o)
    def __pow__(s, o): return E.m('POWER', s, o)
    def __abs__(s): return E.m('ABSOLUTE', s)
def vec(x, y, z):
    n = E.nt.nodes.new('ShaderNodeCombineXYZ')
    for i, v in enumerate((x, y, z)): E.put(v, n.inputs[i])
    return E(n.outputs[0])
def nz(v, detail=2, rough=.5, dist=0.):
    n = E.nt.nodes.new('ShaderNodeTexNoise'); E.put(v, n.inputs['Vector']); n.inputs['Scale'].default_value = 1; n.inputs['Detail'].default_value = detail; n.inputs['Roughness'].default_value = rough; n.inputs['Distortion'].default_value = dist; return E(n.outputs[0])
def ss(x, a, b, lo=0., hi=1.):
    n = E.nt.nodes.new('ShaderNodeMapRange'); n.interpolation_type = 'SMOOTHSTEP'
    for i, v in enumerate((x, a, b, lo, hi)): E.put(v, n.inputs[i])
    return E(n.outputs[0])
def mix(f, a, b):
    n = E.nt.nodes.new('ShaderNodeMix'); n.data_type = 'RGBA'; n.clamp_factor = True; E.put(f, n.inputs[0])
    for v, k in ((a, n.inputs[6]), (b, n.inputs[7])): E.put(v if isinstance(v, E) else (*lin(v), 1), k)
    return E(n.outputs[2])
def solid(fn, rough=.6, metal=0.):
    m = bpy.data.materials.new('m'); m.use_nodes = True; E.nt = m.node_tree; b = E.nt.nodes['Principled BSDF']; b.inputs['Specular IOR Level'].default_value = .3; b.inputs['Metallic'].default_value = metal
    g = E.nt.nodes.new('ShaderNodeNewGeometry'); s = E.nt.nodes.new('ShaderNodeSeparateXYZ'); E.nt.links.new(g.outputs['Position'], s.inputs[0]); n = E.nt.nodes.new('ShaderNodeSeparateXYZ'); E.nt.links.new(g.outputs['True Normal'], n.inputs[0])
    r = fn(E(s.outputs[0]) / U, E(s.outputs[1]) * (-1 / U), E(s.outputs[2]) / U, E(n.outputs[1]), E(n.outputs[2])); E.put(r['c'], b.inputs['Base Color']); E.put(r.get('r', rough), b.inputs['Roughness'])
    if 'h' in r: u = E.nt.nodes.new('ShaderNodeBump'); u.inputs['Strength'].default_value = 1; u.inputs['Distance'].default_value = U; E.put(r['h'], u.inputs['Height']); E.nt.links.new(u.outputs[0], b.inputs['Normal'])
    return m

def walnut(axis, seed, light='#7A5239', dark='#2B1A12', tone=1., marks=(), pores=.75, calm=1.):
    """a board cut from a trunk: rings round a heart that lies beside it, fibre, open pores; axis is the way it grew. marks: rings that wet feet left, (x, z, radius, how dark)"""
    r = random.Random(seed); oa, ou, ov = r.uniform(0, 9000), r.choice((-1, 1)) * r.uniform(30, 95), r.uniform(60, 150)
    def f(x, y, z, ny, nzv):
        al, u, v = (x + oa, y - r.uniform(300, 600), z + ov) if axis == 'x' else (y + oa, x - r.uniform(60, 330), z + ov)
        w = nz(vec(al * .0055, u * .016, v * .016), 2, .5); w2 = nz(vec(al * .018, u * .06, v * .06), 3, .55); R = E.m('SQRT', u * u * .09 + v * v) + w * 34 + w2 * 5
        p = E.m('FRACT', R / 8.); ring = ss(p, .15, .93) * (1 - ss(p, .93, 1.)); fib = nz(vec(al * .035, u * .8, v * .8), 5, .66); fine = nz(vec(al * .10, u * 3.2, v * 3.2), 2, .5); pore = ss(nz(vec(al * .075, u * 2.1 + 9, v * 2.1), 1, .4), .635, .70); cloud = nz(vec(al * .008, u * .03 + 5, v * .03), 2)
        t = ring * .46 * calm + (fib - .5) * 1.35 + (fine - .5) * .42 + (cloud - .5) * .75 * calm + .30 + .2 * (1 - calm); c = mix(t, light, dark); c = mix(pore * pores, c, '#160D08')
        up = ss(ny, .5, .9)          # the top of a shelf: clay dust, and rings where wet feet stood
        dust = up * ss(nz(vec(x * .035, z * .05, 3.), 4, .6), .42, .78) * .34; c = mix(dust, c, '#A89684')
        for mx, mz, mr, md in marks:
            q = E.m('SQRT', (x - mx) * (x - mx) + (z - mz) * (z - mz)) - mr + (nz(vec(x * .12, z * .12, mx), 2) - .5) * 2.4; c = mix(up * md * ((1 - ss(abs(q), .3, 1.5)) + .35 * (1 - ss(q, -2., 0.))), c, '#1A100A')
        return dict(c=mix(1 - tone, c, '#000000') if tone < 1 else c, h=(fib - .5) * .34 + (fine - .5) * .16 - pore * .34 - ring * .10 + (nz(vec(x * .03, y * .03, z * .03), 2) - .5) * .9, r=.42 + (fib - .5) * .25 + dust * .8)
    return solid(f)

def marble(seed=3):
    """grey white, veins that wander, branch and fade; the same through the whole slab so the cut edges carry them on"""
    def f(x, y, z, ny, nzv):
        a = x * .62 + y * .78; b = y * .62 - x * .78; q = vec(a * .0030 + seed, b * .013, z * .012); w1 = nz(vec(a * .0042, b * .010 + 4, z * .01 + seed), 3, .5) - .5; w2 = nz(vec(a * .018, b * .035 + 2, z * .03 + seed), 4, .55) - .5
        n1 = nz(vec(a * .0011, b * .0100 + w1 * .95 + w2 * .16, z * .010 + seed), 2, .45); n2 = nz(vec(a * .0030 + 7, b * .026 + w1 * 1.6 + w2 * .45, z * .02), 3, .5); n3 = nz(vec(a * .008 + 3, b * .055 + w1 * 2 + w2 * 1.1, z * .05), 4, .55); live = nz(vec(a * .0042 + 11, b * .009, seed), 3); thin = nz(vec(a * .03, b * .05, 5.), 3)
        v1 = (1 - ss(abs(n1 - .5), .0, .006 + thin * .022)) * ss(live, .38, .62); halo = (1 - ss(abs(n1 - .5), .0, .12)) * ss(live, .28, .66); v2 = (1 - ss(abs(n2 - .5), .0, .004 + thin * .014)) * ss(live, .44, .70); v3 = (1 - ss(abs(n3 - .47), .0, .010)) * .5
        cl = nz(q, 4, .55); gr = nz(vec(x * 1.6, y * 1.6, z * 1.6), 2, .6); c = mix(ss(cl, .32, .72), '#DBD9D6', '#C4C4C5'); c = mix(halo * .42, c, '#A3A5AA'); c = mix(v3 * .30, c, '#9EA0A5'); c = mix(v2 * .55, c, '#85878E'); c = mix(v1 * .78, c, '#6B6D75'); c = mix((gr - .5) * .22 + .05, c, '#F4F3F1')
        return dict(c=c, h=(gr - .5) * .07 - v1 * .10 + (nz(vec(x * .05, y * .05, 1.), 2) - .5) * .25, r=.46 + (gr - .5) * .2)
    return solid(f)
def brass(rough=.28, seed=1): return solid(lambda x, y, z, ny, n: dict(c=mix(nz(vec(x * .25, y * .25, z * .25 + seed), 3, .6) * .5, '#C09450', '#8A6230'), h=(nz(vec(x * .5, y * 9, z * 9), 2) - .5) * .02, r=rough + (nz(vec(x * .4, y * .4, z), 3) - .5) * .22), metal=1.)

def board(x0, y0, z0, x1, y1, z1, mat, bevel=1., seg=3):
    bpy.ops.mesh.primitive_cube_add(size=1, location=((x0 + x1) / 2 * U, -(y0 + y1) / 2 * U, (z0 + z1) / 2 * U)); o = bpy.context.object; o.scale = ((x1 - x0) * U, (y1 - y0) * U, (z1 - z0) * U); bpy.ops.object.transform_apply(location=False, scale=True)
    b = o.modifiers.new('b', 'BEVEL'); b.width = bevel * U; b.segments = seg; o.data.materials.append(mat); bpy.ops.object.shade_auto_smooth(angle=.7) if hasattr(bpy.ops.object, 'shade_auto_smooth') else None; return o

def grid_mesh(P, mat, wrap=True, col=None, flip=False):
    """P: m x n x 3 in page px"""
    m, n = P.shape[:2]; i = np.arange(m * n).reshape(m, n); j = np.roll(i, -1, 1) if wrap else i[:, 1:]; a = i if wrap else i[:, :-1]
    q = np.stack([a[:-1], j[:-1], j[1:], a[1:]], -1).reshape(-1, 4); q = q[:, ::-1] if flip else q; k = len(q)
    me = bpy.data.meshes.new('g'); me.vertices.add(m * n); me.vertices.foreach_set('co', (P * [U, -U, U]).astype(np.float32).ravel()); me.loops.add(k * 4); me.loops.foreach_set('vertex_index', q.ravel().astype(np.int32)); me.polygons.add(k); me.polygons.foreach_set('loop_start', np.arange(0, k * 4, 4, dtype=np.int32)); me.polygons.foreach_set('use_smooth', np.full(k, True)); me.update(calc_edges=True); me.materials.append(mat)
    if col is not None: at = me.color_attributes.new('Col', 'FLOAT_COLOR', 'POINT'); at.data.foreach_set('color', np.concatenate([col, np.ones((m, n, 1))], -1).astype(np.float32).ravel())
    o = bpy.data.objects.new('g', me); link(o); return o

def nz2(m, n, lo, hi, seed, stretch=1.):
    """grain on a wall that closes round: sizes lo to hi in samples, stretch: longer round the pot"""
    fy_, fx_ = np.meshgrid(np.fft.fftfreq(m), np.fft.rfftfreq(n), indexing='ij'); f = np.hypot(fy_, fx_ * stretch) + 1e-9
    g = np.fft.irfft2(np.fft.rfft2(np.random.default_rng(seed).standard_normal((m, n))) * f ** -1. * np.exp(-(f * lo) ** 2) * (1 - np.exp(-(f * hi) ** 2)), s=(m, n)); return (g - g.mean()) / g.std()
def soft1(n, w, seed): k = np.hanning(2 * w + 1); g = np.convolve(np.random.default_rng(seed).standard_normal(n + 2 * w), k / k.sum(), 'valid'); return (g - g.mean()) / g.std()

def through(half, step=.4):
    """a soft line through the points of a half section, a point every step px"""
    p = np.array(half, float); q = np.r_[p[:1] * 2 - p[1:2], p, p[-1:] * 2 - p[-2:-1]]; s = np.linspace(0, 1, 25)[:-1, None]
    o = [.5 * (2 * b + (c - a) * s + (2 * a - 5 * b + 4 * c - d) * s ** 2 + (3 * b - a - 3 * c + d) * s ** 3) for a, b, c, d in zip(q, q[1:], q[2:], q[3:])]; q = np.r_[np.concatenate(o), p[-1:]]
    d = np.r_[0, np.cumsum(np.hypot(*np.diff(q, axis=0).T))]; u = np.arange(0, d[-1], step); return np.c_[np.interp(u, d, q[:, 0]), np.interp(u, d, q[:, 1])]

def claymat():
    m = bpy.data.materials.new('clay'); m.use_nodes = True; E.nt = m.node_tree; b = E.nt.nodes['Principled BSDF'].inputs; b['Specular IOR Level'].default_value = .2; b['Roughness'].default_value = .92; a = E.nt.nodes.new('ShaderNodeAttribute'); a.attribute_name = 'Col'; E.nt.links.new(a.outputs['Color'], b['Base Color']); return m
CLAY = claymat()
CLAYS = {'buff': '#CDBBA4', 'red': '#C08463', 'white': '#D3CEC6', 'grey': '#BDB4A8', 'dark': '#8C7263'}
wrap = lambda a: (a + pi) % (2 * pi) - pi

def pot(cx, fy, cz, half, clay, seed, n=1100, oval=.012, tri=.006, lean=(0, 0), rim=.5, rings=(.42, 5.), dents=(), facets=None, flutes=None, lines=(), wave=None, seam=None, slip=None, chips=(), spout=None, trim=8., speck=.0):
    """a pot off the wheel, thrown by one hand. half: (radius, height) from the foot up, over the lip, down inside. angles: 90 degrees faces the person"""
    r_ = np.random.default_rng(seed); q = through(half); lip = int(np.argmax(q[:, 1])); m = len(q); a = np.linspace(-pi / 2, 1.5 * pi, n, endpoint=False)[None]; r0, h0 = q[:, :1], q[:, 1:]; HH = h0.max(); out = (np.arange(m) <= lip)[:, None] * 1.; r = np.repeat(r0, n, 1); h = np.repeat(h0, n, 1); deg = np.radians
    amp, pitch = rings[0] * .40, rings[1]; line = soft1(6000, 105, seed + 1) + .30 * soft1(6000, 42, seed + 2); up = np.clip((h0 - trim) / 5, 0, 1)          # finger ridges climb one turn at a time; below trim the foot was cut
    ph = (h - pitch * (a + pi / 2) / (2 * pi)) / 130 * 6000 + 900; r += np.interp(ph, np.arange(6000), line) * amp * np.where(out > 0, up, 1.4)
    r += out * (1 - up) * .09 * np.interp(h * 34 + 300, np.arange(6000), soft1(6000, 22, seed + 3)); r *= 1 + oval * np.cos(2 * (a - r_.uniform(0, 6))) + tri * np.cos(3 * (a - r_.uniform(0, 6))) * (h / HH)
    k = np.clip(h / HH, 0, 1) ** 5; h += k * rim * (np.sin(a + r_.uniform(0, 6)) + .5 * np.sin(2 * a + r_.uniform(0, 6)) + .25 * np.sin(5 * a + r_.uniform(0, 6)))
    if facets:
        c, cut, lo, hi, tw = facets
        for i in range(c): t = 2 * pi * (i + r_.uniform(-.09, .09)) / c + tw * (h - lo) / 60; dep = cut * r_.uniform(.75, 1.15); w = np.clip((h - lo) / 4, 0, 1) * np.clip((hi - h) / 2.4, 0, 1); flat = (r0 - dep) / np.maximum(np.cos(np.clip(wrap(a - t), -1.2, 1.2)), .3); r = np.where((abs(wrap(a - t)) < 1.1) & (out > 0), np.minimum(r, flat + (1 - w) * 9), r)
    if flutes:
        c, cut, lo, hi, tw = flutes; t = a + tw * h / 60; s = abs(np.cos(t * c / 2)) ** 3; r += out * cut * (s - .75) * np.clip((h - lo) / 5, 0, 1) * np.clip((hi - h) / 3, 0, 1); r += (1 - out) * -.25 * cut * s * np.clip((h - lo) / 8, 0, 1)
    for hi, w, d in lines: r -= out * d * np.exp(-((h - hi - .35 * np.sin(a * 3 + hi)) / w) ** 2)
    if wave:
        lo, amp2, c, teeth, gap = wave
        for i in range(teeth): r -= out * .62 * np.exp(-((h - lo - i * gap - amp2 * np.sin(c * a + .25 * np.sin(2 * a))) / .42) ** 2)
    if seam: r += out * (.75 * np.exp(-((h - seam - .5 * np.sin(2 * a + 1)) / 1.1) ** 2) + .5 * np.tanh((h - seam) / 3))
    for ad, hd, dep, sa, sh in dents: r -= dep * np.exp(-((wrap(a - deg(ad)) * r0 / sa) ** 2 + ((h - hd) / sh) ** 2)) * np.where(out > 0, 1, .9)
    if spout: ad, pull, wide = spout; g = np.exp(-(wrap(a - deg(ad)) / wide) ** 2) * k; r += pull * g; h += pull * .22 * g; r -= pull * .35 * np.exp(-((abs(wrap(a - deg(ad))) - wide * 1.9) / .3) ** 2) * k
    for ad, wide, dep in chips: g = np.exp(-(wrap(a - deg(ad)) / wide) ** 4) * np.clip((h - HH + 2.6) / 2.6, 0, 1.2); h -= dep * g * (1 + .3 * nz2(m, n, 2, 12, seed + 8, 3.2)); r -= .4 * dep * g * out
    g1, g2 = nz2(m, n, 1.2, 7, seed + 4, 3.2), nz2(m, n, 8, 60, seed + 5, 7.); r += g1 * .016 + g2 * .11
    x = cx + r * np.cos(a) + lean[0] * h; z = cz + r * np.sin(a) + lean[1] * h; P = np.stack([x, fy - h, z], -1)
    base = lin(CLAYS[clay]); c = base[None, None] * np.ones((m, n, 1)); v = 1 + .040 * g2 + .030 * g1 + .055 * nz2(m, n, 40, 400, seed + 6, 5.); c = c * np.clip(v, .7, 1.3)[..., None]
    drag = np.clip(nz2(m, n, 1.2, 14, seed + 7, 50.), 0, 3); c *= (1 - .045 * drag * out)[..., None]          # grit dragged round by the rib
    mouth = r0[lip, 0]; c *= (1 - (1 - out) * .66 * np.clip(1.15 - 1.3 * mouth / HH, 0, 1) * np.clip((HH - h) / (1.1 * mouth), 0, 1) ** .7)[..., None]          # the inside dries last and gets no light: darker the deeper it goes
    if slip:
        col, hi, dr = slip; edge = hi + .8 * np.sin(a * 2 + 1) + .5 * np.interp((a * 180 / pi + 90) / 360 * 6000, np.arange(6000), soft1(6000, 170, seed + 9)); drip = np.zeros_like(a)
        for i in range(dr): t, w, d = r_.uniform(-.2, pi + .2), r_.uniform(.055, .085), r_.uniform(4, 12); drip = np.maximum(drip, d * np.sqrt(np.clip(1 - (wrap(a - t) / w) ** 2, 0, 1)) + 1.6 * np.exp(-(wrap(a - t) / (w * 2.2)) ** 2))
        s = np.clip((h - edge + drip) / .5 + .5, 0, 1) * np.where(out > 0, 1, np.clip((h - hi * .2) / 1, 0, 1)); deep = 1 - (1 - out) * .55 * np.clip((HH - h) / (1.1 * mouth), 0, 1) ** .7; c = c * (1 - s[..., None]) + lin(col) * (deep * np.clip(1 + .05 * g2, .8, 1.2))[..., None] * s[..., None]; P[..., 0] += .45 * s * np.cos(a); P[..., 2] += .45 * s * np.sin(a)
    if speck:
        s = nz2(m, n, 1.1, 3.4, seed + 10, 3.4); c *= (1 - np.clip(s - speck, 0, 1) * .75)[..., None]
    for i in range(3):          # a thumb with dry slip on it was here
        t, hh_, sz = r_.uniform(.3, 2.8), r_.uniform(.25, .8) * HH, r_.uniform(2.6, 3.8); d = np.hypot(wrap(a - t) * r0 / sz, (h - hh_) / (sz * 1.35)); w = np.clip(1.15 - d, 0, 1) * out * (.55 + .45 * np.sin((d * 7 + .6 * np.sin(a * 9)) * 2.6)); c = c * (1 - .16 * w[..., None]) + .16 * w[..., None] * np.minimum(base * 1.35, .9)
    c *= (1 - .10 * np.exp(-((h - HH) / 1.2) ** 2) * 0 + .10 * np.exp(-((h - HH) / 1.6) ** 2))[..., None]          # the lip was wiped
    grid_mesh(P, CLAY, True, np.clip(c, 0, 1)); return dict(cx=cx, fy=fy, cz=cz, H=HH)

def strap(p, ang, path, wide, thick, clay, seed, groove=.5):
    """a pulled handle: path is (out from the middle, height), wide and thick at its two ends and the middle"""
    q = through(path, .5); m = len(q); n = 64; s = np.linspace(0, 1, m); t = np.gradient(q, axis=0); t /= np.linalg.norm(t, axis=1)[:, None]; nx, nh = -t[:, 1], t[:, 0]; w = np.interp(s, [0, .12, .5, .88, 1], wide)[:, None] / 2; k = np.interp(s, [0, .12, .5, .88, 1], thick)[:, None] / 2
    b = np.linspace(0, 2 * pi, n, endpoint=False)[None]; cu, su = np.sign(np.cos(b)) * abs(np.cos(b)) ** .8, np.sign(np.sin(b)) * abs(np.sin(b)) ** .8; g = nz2(m, n, 2, 14, seed) * .07; kk = k * (1 + g) - groove * np.exp(-(cu / .35) ** 2) * (s[:, None] * (1 - s[:, None]) * 4) * .7
    o = q[:, :1] + su * kk * nx[:, None]; hh_ = q[:, 1:] + su * kk * nh[:, None]; side = cu * w * (1 + .02 * nz2(m, n, 6, 40, seed + 1)); A = math.radians(ang); P = np.stack([p['cx'] + o * math.cos(A) - side * math.sin(A), p['fy'] - hh_, p['cz'] + o * math.sin(A) + side * math.cos(A)], -1)
    c = lin(CLAYS[clay])[None, None] * np.clip(1 + .05 * nz2(m, n, 3, 30, seed + 2) + .03 * nz2(m, n, 1.2, 5, seed + 3), .7, 1.3)[..., None]; grid_mesh(P, CLAY, True, c, True)

def tidy(p, ang, rad, h, size, clay, seed):
    """the clay smeared round the end of a handle, with the thumb that pressed it"""
    m, n = 60, 90; t = np.linspace(0, 1, m)[:, None]; b = np.linspace(0, 2 * pi, n, endpoint=False)[None]; rr = size * t * (1 + .12 * np.sin(b * 2 + seed) + .07 * np.sin(b * 3)); up = (1 - t ** 2) * size * .34 - .30 * size * np.exp(-((t * np.cos(b) - .1) ** 2 + (t * np.sin(b) + .25) ** 2) / .10) + .03 * nz2(m, n, 3, 14, seed)
    A = math.radians(ang); side, hh_ = rr * np.cos(b), rr * np.sin(b) * 1.15; o = rad + up - side ** 2 / (2 * rad) - .4; P = np.stack([p['cx'] + o * math.cos(A) - side * math.sin(A), p['fy'] - h - hh_, p['cz'] + o * math.sin(A) + side * math.cos(A)], -1)
    grid_mesh(P, CLAY, True, lin(CLAYS[clay])[None, None] * np.clip(1 + .05 * nz2(m, n, 3, 20, seed + 1), .7, 1.3)[..., None], True)
```

- `pot(x, y, z, half, clay, seed, ...)` stands on its foot at x, y, z deep in
  the niche. `half` runs from the foot up, over the lip and down inside. Angles
  are in degrees, 90 faces the person. `dents` are (angle, height, how deep, how
  wide, how high), `chips` (angle, width, depth), `rings` (how strong, how far
  apart), `lines` cut in, `facets` and `flutes` (how many, depth, from, to,
  twist), `slip` (colour, down to which height, how many runs), `spout`, `seam`,
  `lean`, `oval`.
- `strap()` pulls a handle onto it and `tidy()` smears its lower end on with a
  thumb.
- `walnut()` takes any two wood colours. `calm` lowers the rings where words go
  on it. `solid(fn)` makes any other material: give it colour `c`, height `h` in
  px and roughness `r` from the point's place.

## A niche to test with

A marble wall, a walnut box let into it, three pots: 224 KB and about two
minutes. In a larger scene `air()` takes most of the time, so run it in the
background. A set can be made again alone.

```python
view(.3); a, b, c, d, F = 45, 300, 345, 580, 556; box = lambda x0, y0, x1, y1: np.array([[x0, y0], [x1, y0], [x1, y1], [x0, y1]], float)
def niche():
    sheet([box(-M, -M, W + M, H + M), box(a, b, c, d)], -34, 0, marble(), .8); board(a + 1, b + 1, -100, a + 11, d - 1, -5, walnut('y', 1)); board(c - 11, b + 1, -100, c - 1, d - 1, -5, walnut('y', 2)); board(a + 11.2, b + 1, -100, c - 11.2, b + 11, -5.4, walnut('x', 3))
    for i, (x0, x1) in enumerate([(55, 121), (121, 203), (203, 262), (262, 335)]): board(x0 + .4, b + 4, -104, x1 - .4, d - 4, -90, walnut('y', 20 + i, light='#6B4732', dark='#26170F'), 1.3)
    board(a + 2, b + 2, -112, c - 2, d - 2, -106, plain('#0E0906', 1.), .1)          # something dark behind every gap, or daylight shows through
    board(a + 10.4, F, -100, c - 10.4, d - 1, -10, walnut('x', 5, marks=[(100, -44, 15, .8), (192, -48, 21, .7), (246, -28, 14, .4)]), 1.3)
def pots():
    pot(100, F, -46, [(12.5, 0), (14, 1.4), (15, 6), (20, 20), (22.5, 32), (20.5, 44), (13.5, 56), (8.8, 64), (7.4, 72), (7.9, 80), (10.6, 88), (11.6, 90), (10.8, 91), (9, 88.5), (6, 80), (5, 70)], 'buff', 11, oval=.02, lean=(.018, 0), dents=[(118, 34, 5.2, 9, 11), (52, 25, 3., 7, 8)], speck=1.9)
    p = pot(192, F, -50, [(18, 0), (19.8, 1.4), (22, 9), (26.4, 24), (26.8, 34), (23, 47), (17.6, 58), (16.6, 66), (18.6, 75), (20.4, 80), (19.8, 81.4), (18, 80), (15.6, 70), (15.4, 62), (20, 50)], 'red', 31, rings=(.62, 5.2), spout=(152, 5.2, .30), slip=('#D9CDBB', 63, 3))
    strap(p, -14, [(18.6, 72), (25, 76), (36, 73), (41, 60), (38, 44), (30, 32), (24, 27)], [9, 8, 7, 7, 8.4], [5, 4.2, 3.6, 3.6, 3], 'red', 5); tidy(p, -14, 24.4, 27, 6.2, 'red', 3)
    pot(290, F, -46, [(12.5, 0), (12, .8), (12.4, 4.4), (20, 9), (26.4, 18), (28.4, 29), (27.8, 36), (26.8, 37.6), (25, 36), (24.8, 27), (20, 15.6), (10, 9.4), (2, 8.6)], 'dark', 61, oval=.035, tri=.03, rim=1.5, trim=6, dents=[(60, 22, 2.4, 6, 7), (92, 20, 2., 5.5, 7), (122, 23, 2.6, 6, 8)], speck=2.)
sunat = lambda t: (lambda h: (math.sin(h), -.80 * math.cos(h) + .08, .58 * math.cos(h) + .1))(math.radians((t - 12.4) * 15))          # simplified; work it out for the real place and date when the hour is a fact
niche(); maps('base', colour=88); clear(); pots(); maps('pots', True, 84, 70, back=True); niche(); air({'sky': None, **{str(t): sunat(t) for t in (8, 10, 12.4, 14.5, 16.5)}})
```

On the page, `maps.js` and `stage.js` as in `physical-light.md`, and then:

```js
const { air, ...sets } = MAPS, st = await stage(document.getElementById('cv'), 390, 844, sets, { slant: .3, air }), hours = [8, 10, 12.4, 14.5, 16.5], mid = (v, a = 0, b = 1) => Math.min(b, Math.max(a, v));
const sun = t => { const h = (t - 12.4) * Math.PI / 12; return [Math.sin(h), -.80 * Math.cos(h) + .08, .58 * Math.cos(h) + .1]; };
function show(t, damp) {                                             // damp: how much of the jug is still wet, 0 to 1
  const to = sun(t), i = mid(hours.findIndex(h => h > t), 1, 4), w = mid((t - hours[i - 1]) / (hours[i] - hours[i - 1])), high = mid(-to[1] / .5), c = [1.62, 1.62 * (.73 + .19 * high), 1.62 * (.46 + .34 * high)], sky = .68 + .17 * (1 - high);
  st.place([{ set: 'base' }, { set: 'pots', r: [60, 440, 88, 120], x: 60, y: 440 }, { set: 'pots', r: [150, 440, 92, 120], x: 150, y: 440, wet: [556 - 84 * damp, 5.5, damp ? 1 : 0] }, { set: 'pots', r: [255, 490, 70, 70], x: 255, y: 490 }]);
  st.light({ sun: { to, c, blur: .017, window: { far: 750, pane: [250, 330], bar: 17, soft: .0055 } }, sky: [sky, sky, sky], room: [1.25, 1.18, 1.05], air: [['sky', [sky, sky, sky]], [String(hours[i - 1]), c.map(v => v * (1 - w) * .86)], [String(hours[i]), c.map(v => v * w * .86)]] });
}
show(9.5, .5);
```

The hour is the only number here. Everything the light does comes from it, so a
control that moves the hour moves the whole room: make that control out of the
same wall and the same wood.