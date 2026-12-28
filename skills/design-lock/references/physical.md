# Physical

Read this only when `## Shapes` in the session `DESIGN.md` says `Panel style:
Physical`. The numbers come from two screens: a hike planned on a phone, 390 x
844, built with the kit below and then again as a render, and a home library,
1440 x 900.

**The idea.** The whole screen is one real situation, and the data is made of
its material. In the hike, contour lines are pressed into a sheet of paper;
along the route the same lines become the edges of stacked sheets, and the sun
at each hour throws the shadow you will walk in. In the library the screen is
the shelf: a book is as thick as it is long, a lent book is a gap with a card in
it, and an open book shows what is read and what is left as two stacks of paper.
Figures have a situation too: at closing time in a café, the day's profit is the
length of a row of coins in the counting tray, and what was spent is the coins
that dropped out of that row into the trays below, on the same scale.

**What it is not.** An icon or a picture with volume on an ordinary page, a
wood or paper texture behind ordinary cards, or a room to walk around in. Depth
is not the point: a flat chart printed on the same sheet belongs, a perfect 3D
object beside a normal panel does not.

## Find the situation

Write these five lines under `## Shapes` before drawing anything. At Gate 2 the
three directions are three different situations, not three finishes of one.

- **Where:** the place and the moment this job happens in life (the map spread
  out the night before, standing in front of the shelf).
- **Ground:** the one material that fills the screen to all four edges, in its
  own colour: soil is dark, walnut is brown. Only when the real thing comes in
  any colour, like a painted wall, take the one closest to the ground in the
  contract or the taste file.
- **Light:** the one light and where it comes from. When a fact can move it (the
  hour, on or off), say what the change tells the person. When none can, it
  stays still; do not invent a meaning for it.
- **What carries what:** a list, each figure or state on the screen and the
  thing that carries it. At least three; if the list is short, the situation is
  wallpaper. Choose another, or another style.
- **Where the controls live:** the title, search, filters, the main button and any
  detail view, each named as a part of the place (a label in the shelf edge, a
  tag on the lamp's string, the bookmark). A row of white buttons across the top
  is a toolbar, and an answer like "top right" is not a place.

Choose things you can make look real. Books, coins, sheets, boxes, drawers, tags
and jars are plain shapes, and light alone makes them convincing. Power tools
drawn in code came out as clip art in two test builds, and food, plants, animals
and people are harder still. When the job is full of such things, draw the places they belong to
(a drawer with its label, a painted outline, a hook with a tag), or lay real
cut-out photos into the scene with `paint: 1` and `drawImage`.

## Six moves

Take the ones the situation offers. The first and the fifth are never left out.

1. **One ground.** No panels, bars or cards float over it. What would be a
   panel is a part of the place: a label frame on the shelf edge, a tag on a
   string, a slip of paper.
2. **The drawing becomes the thing.** One function gives both: the printed or
   pressed line continues as the edge of a real layer. The cut face below the
   map uses the same layers, colours and heights as the map.
3. **Cut it open.** A section shows what is inside, with the names on the
   layers themselves.
4. **Amount is matter.** Thickness, height, a stack, a gap. The exact figure is
   printed beside it when someone acts on it.
5. **One light, and states are physical.** Night is the lamp coming on, not a
   dark palette. Pressed is sunk into the sheet. Not a match is a book turned
   round to its page edges. A state is a change of light, height or position
   first, colour second.
6. **Words are there for a reason.** Printed, pressed, on a tag, on a spine, in
   a frame. Nothing hovers.

**Draw things as they are.** In their real order of size: a ladder is not the
size of a hammer, so it leans at the side or runs out of the frame. Each part in
its own material: steel has flat faces, hard edges and shine (`gloss` .5
to .7, `grain` near 0), wood has drawn grain lines and no shine, rubber and cloth
are dull. Everything puffed up, equally round and equally large is a toy set,
and it is the first thing that gives the screen away.

Colours are those of the things in the scene, and like any content they do not
count towards the palette limit. The interface's own accent stays one: the cord
and the pin in the hike. Cream paper with a serif and rust is what everyone
reaches for (`CR-WORLD-001`).

## How fine it has to be

The idea gets a look, the finish keeps it. The first hike had the right idea and
looked cheap: twenty thin steps in one texture, thick grooves with a white rim,
large heavy type. The second changed only these.

- **Few layers, each its own stuff.** Six or seven, thick enough to throw a
  shadow on the next, and told apart by surface before colour (in the hike crumbs,
  cracked clay, split slate, speckled stone and snow).
- **A quiet ground.** Paper, walnut or felt looks smooth until you lean in. What shows from a
  distance is the light falling off slowly across it.
- **Hairlines.** A pressed line is no wider than the thinnest stroke of the type
  and has a dark side only. A white rim all along it is an emboss filter.
- **Edges tell the material.** A cut sheet shows its thickness and a torn,
  lighter core; stone sheds grains at its foot. A clean step is plastic.
- **One hot colour.** Everything else is the natural colour of its material.
  The hot one belongs to the thing you follow or move.
- **Two to four small real things** that belong to the place do more than a
  large one: in the hike a twisted cord, brass nails and an eyelet.
- **Type finer than the things.** One family and no heavy heading competing with
  the material: one large, light figure for the answer, the rest small and
  exact. The hike, planned at a table the night before, has a condensed face at
  60px, a 22px title and 13px for the rest; a screen read while walking starts
  higher. Names are printed on the layers. A hairline with one bend runs from a
  word to its point, and what is measured has ticks.

These are the hike's answers. Another place has its own: a till slip, the print
on a spine, a stamped tag. Keep the fineness, not the map.

## Three ways to make it

Take the first one that is possible and write which in `docs/decisions.md`.

1. **Render it.** With a 3D renderer installed (try `blender --version`), build
   the scene once and light it once per state: `physical-render.md` has the
   parts and a small scene to start from. The screen shows the picture for its
   state; text and controls stay live on top. Use it whenever the states can be
   counted: the hours of a day, on and off, five shelves.
2. **Photograph it.** A real photo, or an image tool the person has, for the
   ground and the objects, with the data drawn to fit and lit from the same
   side. Only where the shape need not come from the data.
3. **Light it live** with the kit below. For scenes that change shape freely
   (any search, any book opened; an amount alone is still 1), and when nothing else is installed. Its finish is
   a step lower: tell the person so, and that a renderer would raise it.

## It still has to work

- **Real controls.** Text, buttons and fields are DOM on top of the canvas; the
  canvas is `aria-hidden`. Targets keep the size their surface asks for, the
  keyboard works, and changes are announced. A control whose shape does not say what it does carries
  the word: the lamp has a tag that reads "Turn on".
- **Read it in every light.** Measure contrast in the darkest and the brightest
  state. Both screens failed their first night (4.2:1 on body text, 1.8:1 on a
  field's hint). Raise the ambient light rather than switching the ink to white.
- **Keep the ground calm behind words:** no pressed lines under running text.
  On busy relief a label sits on a small slip of paper.
- **Looking is not finding.** A scene is for browsing. With more things than
  fit on it, show one group at a time and give it a search that changes the
  scene itself.
- **Leave it out** for dense tables, for a screen watched or worked at for hours,
  and for anything used while driving. Such a screen inside a Physical product
  is plain solid panels on the scene's ground colour.
- **Honest physics.** When the light carries a fact (sun or shade at 09:00), it is
  computed from the data and the words agree with the picture.

## Rules it settles

- The scene has one light in place of `CR-COLOR-006`'s one shadow, and a shadow
  limit in the taste file does not apply inside it. A lamp's pool of light falls
  on things; it is not a halo around a control.
- `CR-CONTENT-007` stands: no noise filter, no wood made of CSS gradients. Here
  the shape is real geometry and the light is computed.
- The scene is the page's image. It needs no stock photo beside it.
- Navigation the surface asks for stays, built as a part of the place: tabs cut
  into the edge, a rail, a tag to go back.
- With a `host` recorded, the interface follows `CR-HOST-001`; the scene is the
  object in `CR-HOST-002`.

## The kit: one light over one height map

Copy it as `relief.js`, or inline it. Every layer is drawn with canvas 2D and
given a height; the shader does sun, sky, shadow, bounce and paper fibre. It is
seen straight on, so DOM text lines up with it. It keeps refining for 150
frames and then stops, about 2 to 3 seconds on a laptop, and is readable from
the first frame. Without WebGL2 it paints the same layout in flat colours.

```js
const r = relief(canvas, 390, 844);                       // CSS px, y down
r.lay({ z: 0, fill: '#DFE0DE', grain: .15, draw: c => c.fillRect(0, 0, 390, 844) });         // the ground
r.lay({ dz: -.9, soft: .2, draw: c => { c.lineWidth = .6; c.stroke(line); } });              // pressed in
r.lay({ z: -12, fill: '#3D5A72', grain: .8, box, draw: c => c.fill(section) });              // cut open
r.lay({ z: 24, paint: 1, box, shape: x => -6 * u(x) ** 2, draw: c => spine(c) });            // a thing, with its own curve and print
r.keep();                                                 // everything above stays still
r.back(box); r.lay({ ... }); r.light({ dir: [-.6, -.6, .6], sun, sky, amb });                // what moves, then the light
```

- `z` puts a layer at a height, `dz` pushes what is there up or down. `fill` is
  one colour; `paint: 1` keeps the colours you drew. `grain` 0 to 1 is fibre,
  `gloss` 0 to 1 is shine, `glow` is a lamp's own light.
- Give `box: [x, y, w, h]` to every small layer; without it the whole screen is
  redrawn. When something moves: `back()` its box, `lay()` it again, `light()`.
- `dir` points to the light: x right, y down, z towards the person. `sun`, `sky` and
  `amb` are one number or one per channel; left out, they are a plain day, and
  with a `lamp` there is no sun. `soft` is how
  blurred its shadow is (.05), `lamp: [x, y, z]` with `lampC` and `lampR` a bulb
  and its size, `win: [x, y, w, h]` a window the sun comes through.
- Give the canvas its size in CSS. The kit draws at up to 2x and 3.3 million
  pixels; `scale` and `max` (frames) override that.

| What | Values that held |
|---|---|
| Pressed line | `dz` -.9, .6px wide, `soft` .2 |
| Stacked sheets | six or seven, 7px each |
| Slip or tag on the ground | 2px above it; a button 5 above, pressed -2.6 |
| Pin head | radius 9, lifted 9 |
| Shelf | front edge 62, back -118, books 20 to 36, a match pulled to 58 |
| Fibre | paper .15, cloth .75, card with small text .14 |
| Day | sun 1.0 to 1.4 per channel, sky .17 to .31, amb .2 to .25, `dir` z .6 |
| Low sun | sun `[1.28, .84, .47]`, `dir` z .1 to .3 |
| Night | no sun, sky .1 to .25, amb .14 to .2, `lampC` `[2.5, 1.75, 1.02]` |

A light from the lower half of the screen turns hills into holes. When the real
light comes from there, turn the scene (the hike has south at the top).

The kit does paper, cloth, wood, card, metal and stone. It does not do glass,
liquid, fur, food or faces. For those use one real photo lit from the same side
as the scene, or an image tool the person has, and draw the data to fit it.

```js
/* One light over one height map. Draw each layer's shape with canvas 2D, say how high it sits;
   the shader gives every layer the same sun, sky, shadow and paper fibre. Units are CSS px, y down. */
function relief(cv, W, H, o = {}) {
  const S = o.scale || Math.min(2, devicePixelRatio || 1, Math.sqrt(3.3e6 / (W * H))), w = Math.round(W * S), h = Math.round(H * S), N = w * h;
  cv.width = w; cv.height = h;
  const Z = new Float32Array(N), C = new Uint8Array(N * 4), M = new Uint8Array(N * 2);   // height, colour + fibre, gloss + glow
  const pad = document.createElement('canvas'); pad.width = w; pad.height = h;
  const cx = pad.getContext('2d', { willReadFrequently: true }), rgb = s => { cx.fillStyle = s; const n = parseInt(cx.fillStyle.slice(1), 16); return [n >> 16, n >> 8 & 255, n & 255]; };
  let top = 0, dirty = [0, 0, w, h], base = null, n = 0, raf = 0, light = {}, tick = 0, wash = 0, per = 3, last = 0;
  const clip = b => { const x = Math.max(0, Math.floor(b[0] * S)), y = Math.max(0, Math.floor(b[1] * S)); return [x, y, Math.min(w, Math.ceil((b[0] + b[2]) * S)) - x, Math.min(h, Math.ceil((b[1] + b[3]) * S)) - y]; };
  const grow = b => { if (!dirty) dirty = [...b]; else { const x = Math.min(dirty[0], b[0]), y = Math.min(dirty[1], b[1]); dirty = [x, y, Math.max(dirty[0] + dirty[2], b[0] + b[2]) - x, Math.max(dirty[1] + dirty[3], b[1] + b[3]) - y]; } };
  /* z: sits at this height. dz: pushes what is there up or down. fill: one colour, or leave out and paint in draw().
     shape(x, y): extra height per point (a spine, a pin head). soft: blur of the edge in px. */
  function lay(l) {
    const [bx, by, bw, bh] = clip(l.box || [0, 0, W, H]); if (bw < 1 || bh < 1) return;
    cx.setTransform(1, 0, 0, 1, 0, 0); cx.clearRect(bx, by, bw, bh); cx.save(); cx.beginPath(); cx.rect(bx, by, bw, bh); cx.clip(); cx.scale(S, S); cx.fillStyle = cx.strokeStyle = l.fill || '#fff'; l.draw(cx);
    if (l.soft) { cx.setTransform(1, 0, 0, 1, 0, 0); cx.globalCompositeOperation = 'copy'; cx.filter = `blur(${l.soft * S}px)`; cx.drawImage(pad, bx, by, bw, bh, bx, by, bw, bh); } cx.restore();
    const d = cx.getImageData(bx, by, bw, bh).data, c = l.fill ? rgb(l.fill) : null, tint = l.fill || l.paint, g = l.grain == null ? -1 : l.grain * 255;
    for (let y = 0; y < bh; y++) for (let x = 0, i = y * bw * 4, k = (by + y) * w + bx; x < bw; x++, i += 4, k++) {
      const a = d[i + 3] / 255; if (!a) continue; const q = l.shape ? l.shape((bx + x + .5) / S, (by + y + .5) / S) : 0;
      if (l.z != null) Z[k] += (l.z + q - Z[k]) * a; else Z[k] += ((l.dz || 0) + q) * a; if (Z[k] > top) top = Z[k];
      if (tint) for (let j = 0; j < 3; j++) C[k * 4 + j] += ((c ? c[j] : d[i + j]) - C[k * 4 + j]) * a;
      if (g >= 0) C[k * 4 + 3] += (g - C[k * 4 + 3]) * a; if (l.gloss != null) M[k * 2] += (l.gloss * 255 - M[k * 2]) * a; if (l.glow != null) M[k * 2 + 1] += (l.glow * 255 - M[k * 2 + 1]) * a;
    }
    grow([bx, by, bw, bh]);
  }
  const probe = document.createElement('canvas').getContext('webgl2'), ok = !!(probe && probe.getExtension('EXT_color_buffer_float')), gl = ok && cv.getContext('webgl2', { antialias: false, alpha: false, preserveDrawingBuffer: true, powerPreference: 'high-performance' }); if (ok) gl.getExtension('EXT_color_buffer_float');
  const FS = `#version 300 es
precision highp float;precision highp int;precision highp sampler2D;
uniform sampler2D tz,tc,tm,tn,th;uniform vec2 res;uniform float S,top,mixA,soft;uniform vec3 L,sunC,skyC,ambC,lamp,lampC;uniform float lampR;uniform vec4 win;uniform int frame;out vec4 o;
uint s;float R(){s=s*747796405u+2891336453u;uint w=((s>>((s>>28u)+4u))^s)*277803737u;w=(w>>22u)^w;return float(w)/4294967296.;}
float z(vec2 p){return texelFetch(tz,ivec2(clamp(p*S,vec2(0),res-1.)),0).r;}
vec4 col(vec2 p){return texelFetch(tc,ivec2(clamp(p*S,vec2(0),res-1.)),0);}
vec3 nrm(vec2 p,float g){float e=1./S;vec2 d=vec2(z(p-vec2(e,0))-z(p+vec2(e,0)),z(p-vec2(0,e))-z(p+vec2(0,e)))/(2.*e);d=clamp(d,-6.,6.);
 vec2 f=(texture(tn,p/190.).xy-.5)*.55+(texture(tn,p.yx/71.+.37).xy-.5)*.75;return normalize(vec3(d+f*g,1));}
/* 1 when nothing stands between p and the light */
float open(vec2 p,float h,vec3 d,float far,int N,out vec2 q,float pw){float D=min(far,(top-h)/max(d.z,.02)*length(d.xy)),l=length(d.xy);q=p;if(D<=.6||l<1e-3)return 1.;vec2 u=d.xy/l;float k=d.z/l;
 for(int i=0;i<N;i++){float t=.7/S+D*pow((float(i)+R())/float(N),pw);q=p+u*t;if(q.x<0.||q.y<0.||q.x*S>=res.x||q.y*S>=res.y)return 1.;if(z(q)>h+k*t+.06)return 0.;}return 1.;}
float pane(vec2 p,vec3 d){if(win.z<=0.)return 1.;vec2 q=(p+d.xy/d.z*420.-win.xy)/win.zw;if(q.x<0.||q.y<0.||q.x>1.||q.y>1.)return 0.;vec2 f=abs(fract(q*vec2(4,3))-.5);return step(f.x,.47)*step(f.y,.475);}
void main(){ivec2 px=ivec2(gl_FragCoord.x,res.y-gl_FragCoord.y);s=uint(px.x)+uint(px.y)*8192u;R();s^=uint(frame)*2654435769u;R();
 vec3 sum=vec3(0);const int K=2;for(int k=0;k<K;k++){vec2 p=(vec2(px)+.5+(vec2(R(),R())-.5)*.9)/S,q;vec4 c=col(p);vec2 m=texelFetch(tm,clamp(ivec2(p*S),ivec2(0),ivec2(res)-1),0).rg;float h=z(p);vec3 n=nrm(p,c.a),a=c.rgb*(1.+(texture(tn,p/53.).z-.5)*.16*c.a),e=vec3(0);
  float A=6.2831853*R(),r=sqrt(R());vec3 d=normalize(L+soft*vec3(r*cos(A),r*sin(A),0));float w=max(0.,dot(n,d)),v=0.;
  if(sunC.r>0.){v=w>0.&&pane(p-d.xy/d.z*h,d)>0.?open(p,h,d,1400.,30,q,1.6):0.;e+=sunC*w*v;}
  if(lampC.r>0.){vec3 b=lamp+lampR*vec3(r*cos(A),r*sin(A),0)-vec3(p,h);float D=length(b);b/=D;float u=max(0.,dot(n,b));if(u>0.)e+=lampC*u*open(p,h,b,D*length(b.xy),22,q,1.3)/(1.+D*D*1.6e-5);}
  A=6.2831853*R();r=sqrt(R());d=normalize(n*1.001+vec3(r*cos(A),r*sin(A),sqrt(1.-r*r))*1.);d=normalize(vec3(d.xy,abs(d.z)+.02));
  if(open(p,h,d,150.,11,q,1.9)>.5)e+=ambC+skyC*(.8+.7*dot(d.xy,normalize(L.xy+1e-4)));
  else{vec4 b=col(q);e+=b.rgb*(ambC*.55+skyC*.35+sunC*.42*max(0.,dot(nrm(q,0.),L)));}
  vec3 f=a*e;if(m.x>0.){vec3 g=reflect(vec3(0,0,-1),n);float t=smoothstep(.80,.97,dot(g,normalize(L+vec3(0,0,.35))));f+=m.x*(t*(sunC*.75*v+lampC*.5+skyC*.5)+.10*skyC);}
  f+=c.rgb*m.y*3.;sum+=min(f,vec3(6));}
 vec3 pr=texelFetch(th,ivec2(gl_FragCoord.xy),0).rgb;o=vec4(mix(pr,sum/float(K),mixA),1);}`;
  const SH = `#version 300 es
precision highp float;uniform sampler2D t;uniform float n;out vec4 o;
void main(){ivec2 p=ivec2(gl_FragCoord.xy),m=textureSize(t,0)-1;vec3 c=texelFetch(t,p,0).rgb;
 if(n<40.){float l=dot(c,vec3(.33)),W=1.;vec3 s=c;int R=n<10.?2:1;for(int y=-R;y<=R;y++)for(int x=-R;x<=R;x++){vec3 v=texelFetch(t,clamp(p+ivec2(x,y),ivec2(0),m),0).rgb;float w=exp(-abs(dot(v,vec3(.33))-l)*(2.5+n*.12));s+=v*w;W+=w;}c=s/W;}
 c=mix(c,.78+.22*(1.-exp(-(c-.78)/.22)),step(.78,c));c=mix(c*12.92,1.055*pow(max(c,vec3(1e-5)),vec3(1./2.4))-.055,step(.0031308,c));o=vec4(c+(fract(sin(dot(gl_FragCoord.xy,vec2(12.99,78.23)))*43758.5)-.5)/255.,1);}`;
  let pa, pb, tx = {}, A, B; const u = {};
  if (ok) {
    const prog = f => { const p = gl.createProgram(); [[gl.VERTEX_SHADER, '#version 300 es\nin vec2 p;void main(){gl_Position=vec4(p,0,1);}'], [gl.FRAGMENT_SHADER, f]].forEach(([t, s]) => { const x = gl.createShader(t); gl.shaderSource(x, s); gl.compileShader(x); if (!gl.getShaderParameter(x, gl.COMPILE_STATUS)) throw Error(gl.getShaderInfoLog(x)); gl.attachShader(p, x); }); gl.bindAttribLocation(p, 0, 'p'); gl.linkProgram(p); return p; };
    pa = prog(FS); pb = prog(SH); gl.bindBuffer(gl.ARRAY_BUFFER, gl.createBuffer()); gl.bufferData(gl.ARRAY_BUFFER, new Float32Array([-1, -1, 3, -1, -1, 3]), gl.STATIC_DRAW); gl.enableVertexAttribArray(0); gl.vertexAttribPointer(0, 2, gl.FLOAT, false, 0, 0); gl.pixelStorei(gl.UNPACK_ALIGNMENT, 1);
    const tex = (f, a = w, b = h, near = true) => { const t = gl.createTexture(); gl.bindTexture(gl.TEXTURE_2D, t); gl.texStorage2D(gl.TEXTURE_2D, 1, f, a, b);[gl.TEXTURE_MIN_FILTER, gl.TEXTURE_MAG_FILTER].forEach(k => gl.texParameteri(gl.TEXTURE_2D, k, near ? gl.NEAREST : gl.LINEAR)); return t; }, fbo = () => { const t = tex(gl.RGBA16F), f = gl.createFramebuffer(); gl.bindFramebuffer(gl.FRAMEBUFFER, f); gl.framebufferTexture2D(gl.FRAMEBUFFER, gl.COLOR_ATTACHMENT0, gl.TEXTURE_2D, t, 0); return { t, f }; };
    tx.z = tex(gl.R32F); tx.c = tex(gl.SRGB8_ALPHA8); tx.m = tex(gl.RG8); A = fbo(); B = fbo();
    /* paper fibre: slopes in xy, mottling in z, tiles at 512 */
    const Q = 512, f = new Float32Array(Q * Q), rd = (() => { let a = 7; return () => (a = (a * 16807) % 2147483647) / 2147483647; })();
    for (let i = 0; i < 5200; i++) { let x = rd() * Q, y = rd() * Q, t = rd() * 6.28, l = 8 + rd() * 34, v = (rd() - .42) * .9, b = (rd() - .5) * .09; for (let j = 0; j < l; j++) { t += b; x += Math.cos(t); y += Math.sin(t); f[((y | 0) & 511) * Q + ((x | 0) & 511)] += v; } }
    for (let i = 0; i < Q * Q; i++) f[i] += (rd() - .5) * .7; const bl = (a, r) => { const b = new Float32Array(a.length); for (let y = 0; y < Q; y++) for (let x = 0; x < Q; x++) { let s = 0, c = 0; for (let j = -r; j <= r; j++) for (let i = -r; i <= r; i++) { s += a[((y + j) & 511) * Q + ((x + i) & 511)]; c++; } b[y * Q + x] = s / c; } return b; }, f1 = bl(f, 1), f6 = bl(f, 6), px = new Uint8Array(Q * Q * 4);
    for (let y = 0; y < Q; y++) for (let x = 0; x < Q; x++) { const g = (a, i, j) => a[((y + j) & 511) * Q + ((x + i) & 511)], i = (y * Q + x) * 4, dx = g(f1, -1, 0) - g(f1, 1, 0) + 5 * (g(f6, -1, 0) - g(f6, 1, 0)), dy = g(f1, 0, -1) - g(f1, 0, 1) + 5 * (g(f6, 0, -1) - g(f6, 0, 1)); px[i] = 128 + dx * 150; px[i + 1] = 128 + dy * 150; px[i + 2] = 128 + g(f6, 0, 0) * 420; px[i + 3] = 255; }
    tx.n = tex(gl.RGBA8, Q, Q, false); gl.texSubImage2D(gl.TEXTURE_2D, 0, 0, 0, Q, Q, gl.RGBA, gl.UNSIGNED_BYTE, px);[gl.TEXTURE_WRAP_S, gl.TEXTURE_WRAP_T].forEach(k => gl.texParameteri(gl.TEXTURE_2D, k, gl.REPEAT));
  }
  const loc = (p, k) => u[k] || (u[k] = gl.getUniformLocation(p, k)), bind = (p, k, i, t) => { gl.activeTexture(gl.TEXTURE0 + i); gl.bindTexture(gl.TEXTURE_2D, t); gl.uniform1i(loc(p, k), i); };
  function push() {
    if (!dirty) return; const [x, y, a, b] = dirty; dirty = null; gl.pixelStorei(gl.UNPACK_ROW_LENGTH, w); gl.pixelStorei(gl.UNPACK_SKIP_PIXELS, x); gl.pixelStorei(gl.UNPACK_SKIP_ROWS, y);
    [[tx.z, gl.RED, gl.FLOAT, Z], [tx.c, gl.RGBA, gl.UNSIGNED_BYTE, C], [tx.m, gl.RG, gl.UNSIGNED_BYTE, M]].forEach(([t, f, k, d]) => { gl.bindTexture(gl.TEXTURE_2D, t); gl.texSubImage2D(gl.TEXTURE_2D, 0, x, y, a, b, f, k, d); });
    [gl.UNPACK_ROW_LENGTH, gl.UNPACK_SKIP_PIXELS, gl.UNPACK_SKIP_ROWS].forEach(k => gl.pixelStorei(k, 0));
  }
  function frame(t) {
    if (last && t - last > 45) per = 1; last = t; raf = 0; push(); gl.useProgram(pa); const l = light; gl.viewport(0, 0, w, h);
    bind(pa, 'tz', 0, tx.z); bind(pa, 'tc', 1, tx.c); bind(pa, 'tm', 2, tx.m); bind(pa, 'tn', 3, tx.n); gl.uniform2f(loc(pa, 'res'), w, h); gl.uniform1f(loc(pa, 'S'), S); gl.uniform1f(loc(pa, 'top'), top + .5); gl.uniform1f(loc(pa, 'soft'), l.soft ?? .05); gl.uniform1f(loc(pa, 'lampR'), l.lampR || 14);
    const v3 = x => x.length ? x : [x, x, x], v = Math.hypot(...l.dir); gl.uniform3f(loc(pa, 'L'), ...l.dir.map(x => x / v)); ['sun', 'sky', 'amb', 'lampC'].forEach((k, i) => gl.uniform3f(loc(pa, ['sunC', 'skyC', 'ambC', 'lampC'][i]), ...v3(l[k] ?? [l.lamp ? 0 : [1.2, 1.15, 1.08], .2, .22, 0][i]))); gl.uniform3f(loc(pa, 'lamp'), ...(l.lamp || [0, 0, 99])); gl.uniform4f(loc(pa, 'win'), ...(l.win || [0, 0, 0, 0]));
    for (let i = 0; i < per; i++) { bind(pa, 'th', 4, A.t); gl.bindFramebuffer(gl.FRAMEBUFFER, B.f); gl.uniform1i(loc(pa, 'frame'), ++tick); gl.uniform1f(loc(pa, 'mixA'), 1 / (n + 1)); gl.drawArrays(gl.TRIANGLES, 0, 3); if (wash) wash--; else n++;[A, B] = [B, A]; }
    gl.useProgram(pb); gl.bindFramebuffer(gl.FRAMEBUFFER, null); gl.uniform1f(gl.getUniformLocation(pb, 'n'), n); gl.activeTexture(gl.TEXTURE0); gl.bindTexture(gl.TEXTURE_2D, A.t); gl.uniform1i(gl.getUniformLocation(pb, 't'), 0); gl.drawArrays(gl.TRIANGLES, 0, 3);
    api.n = n; if (n < (o.max || 150)) kick(); else last = 0;
  }
  const kick = () => { if (!raf) raf = requestAnimationFrame(frame); };
  /* no WebGL2: the same layout, flat colours, no light */
  const flat = () => { const c = cv.getContext('2d'); if (!c) return; const d = c.createImageData(w, h); d.data.set(C); for (let i = 3; i < d.data.length; i += 4) d.data[i] = 255; c.putImageData(d, 0, 0); };
  const api = {
    n: 0, lay, Z, C, M, w, h, S, ok, at: (x, y) => Z[Math.min(h - 1, Math.max(0, y * S | 0)) * w + Math.min(w - 1, Math.max(0, x * S | 0))],
    /* keep() freezes the still part; back(box) puts it back before the moving layers are laid again */
    keep() { base = { Z: Z.slice(), C: C.slice(), M: M.slice() }; },
    back(b) { const [x, y, a, c] = clip(b); for (let j = y; j < y + c; j++) { const s = j * w + x, e = s + a; Z.set(base.Z.subarray(s, e), s); C.set(base.C.subarray(s * 4, e * 4), s * 4); M.set(base.M.subarray(s * 2, e * 2), s * 2); } grow([x, y, a, c]); },
    light(l) { light = l; api.go(); }, go(now) { if (!ok) return flat(); n = now ? 0 : Math.min(n, 7); wash = n < 7 ? 0 : 20; kick(); }
  };
  return api;
}
```

## Check on the render

- **At 3x.** Crop an edge, a line and an object. Each has to pass for a photo of
  its material. With a reference picture, put its crop beside yours at the same
  size and name what it has that yours lacks; the worst one goes back.
- **Take the material away.** Picture the same screen as an ordinary list or
  chart. Name what it no longer says, or what the person no longer does by hand
  (a coin lifted out of the row before it is booked). Nothing to name means the
  material is wallpaper: rebuild from "What carries what".
- **Cover the main thing.** If an ordinary interface is left, the scene stops
  at the object: carry the ground, the light and the labels to the edges.
- **One light.** Every shadow falls the same way, controls included.
- **Two states side by side** (day and night, or before and after). The scene
  changed, not only a label.
- Contrast in each state; text, targets and keyboard as on any screen.
- One capture with WebGL off (`getContext` returns null for `webgl2`), or for a
  render with its pictures blocked: the layout holds.
- **Toy check.** Name five things from the picture alone, without their labels.
- `prefers-reduced-motion`: your own animation jumps to its end state.
