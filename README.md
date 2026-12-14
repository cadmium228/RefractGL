<div align="center">
  <h1>RefractGL</h1>
  <p>Shader-based liquid glass for ordinary DOM elements.<br>Refraction, dispersion, blur and reflections in one GPU draw call.</p>
  <p><a href="README.md"><strong>English</strong></a> · <a href="README.ru.md">Русский</a></p>
  <p><a href="https://sellset.cyou/demo.html">Demo</a> · <a href="#material-presets">Material presets</a> · <a href="#api">API</a></p>
  <p>
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-2ea44f?style=flat-square" alt="License: MIT"></a>
    <a href="#without-webgl2"><img src="https://img.shields.io/badge/renders%20on-WebGL2%20%2B%20WebGPU-5b6cf0?style=flat-square" alt="WebGL2 + WebGPU"></a>
    <a href="package.json"><img src="https://img.shields.io/badge/dependencies-0-brightgreen?style=flat-square" alt="No dependencies"></a>
    <a href="refractgl.js"><img src="https://img.shields.io/badge/size-35%20kB%20gzipped-blue?style=flat-square" alt="Size: 35 kB gzipped"></a>
    <a href="#how-it-works"><img src="https://img.shields.io/badge/draw%20calls-1%20per%20frame-blueviolet?style=flat-square" alt="One draw call per frame"></a>
    <a href="https://github.com/cadmium228/RefractGL/stargazers"><img src="https://img.shields.io/github/stars/cadmium228/RefractGL?style=flat-square&logo=github" alt="GitHub stars"></a>
  </p>
</div>

[![RefractGL demo: glass card, capsules and dock over a mountain photo](docs/hero.jpg)](https://sellset.cyou/demo.html)

<p align="center"><sub><a href="https://sellset.cyou/demo.html">Open the demo</a>: no server needed. Drag the lens, change any of the 42 options, save the result to a file.</sub></p>

```html
<script src="refractgl.js"></script>
<script>
  RefractGL.setBackdrop(document.querySelector('img.wallpaper'));
  new RefractGL('#toolbar', { preset: 'ios' });
  new RefractGL('#sidebar', { preset: 'frosted', blur: 30 });
</script>
```

**Contents:** [Features](#features) · [Quick start](#quick-start) · [Material presets](#material-presets) · [Options](#options) · [How it works](#how-it-works) · [API](#api) · [Saving and loading settings](#saving-and-loading-settings) · [Backdrop source](#backdrop-source) · [Performance](#performance) · [Without WebGL2](#without-webgl2) · [Limitations](#limitations) · [Integration](#integration) · [Demo](#demo) · [Licence](#licence)

## Features

- 🧊 **Glass optics.** The bevel profile sets the surface normal. The shader refracts each colour channel separately, blends `edgeBlur` into `blur` and fades the tint towards the rim. A narrow, directional highlight moves with the pane.
- 🎛 **20 materials, 42 options.** Liquid Glass (Regular, Clear and Tinted), visionOS, Windows Acrylic and Mica, frosted, smoked, ice, crystal, magnifier, bubble, fluted, water drop, sandblasted, dichroic, glass blocks, polished chrome, obsidian, rose. Mix them, animate them, or write your own.
- 🌊 **Real distortions, not just blur.** Rippled and ribbed glass, fine grain, mosaic, bulge, chromatic shift across the pane, rainbow sheen on the rim, relief on the bevel. All of it in the same shader.
- 🖼 **Any backdrop.** An `<img>`, a `<video>`, a `<canvas>` you paint yourself, a `VideoFrame` or an image bitmap; one upload per change, one shared blur pyramid.
- ⚡ **Cheap at rest.** Redraws only what changed, sleeps when nothing moves, uploads a video once per frame of the video on Chromium. One context, one draw call.
- 🧩 **Real DOM stays real.** The glass is a `<canvas>` inside the element: clicks, focus, hover, accessibility, z-index, `position: fixed/sticky`, transforms and text selection all keep working. Integrations for React and Vue are below.
- 🎨 **Made for interfaces.** 42 options, typed schema for building your own panel, JSON save/load, presets as data, tweening with springs, reduced-motion and forced-colours handling, text-on-glass contrast helpers in the demo.

## Quick start

### `<script>` tag

```html
<img class="wallpaper" src="photo.jpg" crossorigin="anonymous" alt="">
<nav class="toolbar">…</nav>

<script src="refractgl.js"></script>
<script>
  RefractGL.setBackdrop(document.querySelector('.wallpaper'));
  const glass = new RefractGL('.toolbar', { thickness: 20, blur: 6 });
</script>
```

The glass element needs a transparent background: the glass layer sits underneath its content.

### ES modules and bundlers

```js
import RefractGL from './refractgl.mjs';
// or: const RefractGL = require('./refractgl.js');
```

The folder can be installed as a package (`npm install ./refractgl` or through a workspace): `package.json` exposes `refractgl.js` for `require`, `refractgl.mjs` for `import` and the types, so both `import RefractGL from 'refractgl'` and `require('refractgl')` work. The package is marked `"sideEffects": false`; the ES wrapper imports the library with a binding, so a bundler will not drop it.

### Running the demo

Open `demo.html` in a browser; no server is needed. The photos load from Unsplash; offline, use the "Upload your photo" button.

### Files

| File | Contents |
|---|---|
| `refractgl.js` | The library: global `window.RefractGL` and CommonJS |
| `refractgl.mjs` | Wrapper for `import RefractGL from './refractgl.mjs'` |
| `refractgl.d.ts` | TypeScript types |
| `package.json` | For npm and bundlers: `main`, `module`, `types`, `exports` |
| `demo.html` | Demo and settings playground |
| `docs/` | Screenshots and the lens animation used here |
| `README.md` | This file |
| `LICENSE` | MIT licence |

## Material presets

A preset sets the whole material except for the shape (`radius`, `thickness`). Missing options come from `RefractGL.DEFAULTS`. Switching from `lens` to `ios` changes `zoom` from 1.5 to 1.01. Use `RefractGL.preset('ios')` for the full set of material options or `RefractGL.PRESETS.ios.options` for the explicit values.

[![Twenty materials over a city photo: Liquid Glass Regular, Clear, Tinted, frosted, visionOS, smoked, ice, crystal, magnifier, bubble, acrylic, mica, fluted, water, etched, dichroic, blocks, chrome, obsidian, rose](docs/presets.jpg)](https://sellset.cyou/demo.html)

All twenty materials over the same photo, in the order shown below. Each pane has an 18 px bevel.

| `id` | Name | What it looks like | `blur` |
|---|---|---|---|
| `ios` | Liquid Glass · Regular | An adaptive tint follows the backdrop. A clear bevel frames a softly blurred centre with `zoom: 1.01` and subtle colour separation (`dispersion: 0.12`). | 12 |
| `iosClear` | Liquid Glass · Clear | Very little blur keeps fine detail visible through the centre at the same `zoom: 1.01` as Regular. | 1.5 |
| `iosTinted` | Liquid Glass · Tinted | A denser adaptive tint and stronger blur subdue busy backgrounds. | 22 |

| `id` | Name | What it looks like | `blur` | `edgeBlur` | `refraction` | `dispersion` | `zoom` | `tint` |
|---|---|---|---|---|---|---|---|---|
| `frosted` | Frosted Glass | A milky centre softens detail but keeps the backdrop colours. A narrow strip of clear glass bends the image at the rim. | 24 | 1.5 | 0.72 | 0.05 | 1 | `rgba(250,252,255,0.24)` |
| `visionos` | visionOS Glass | A softly blurred grey pane in the style of visionOS windows. The tint follows the backdrop and a fine highlight catches the top edge. | 32 | 5 | 0.44 | 0 | 1 | `rgba(132,135,144,0.4)` |
| `smoked` | Smoked Glass | A charcoal tint dims the backdrop without losing its colour. The bevel brings the image back into focus. | 12 | 1 | 0.82 | 0.08 | 1 | `rgba(22,25,32,0.52)` |
| `ice` | Ice | A pale blue haze clears at the bevel, where a cool glint picks out a fine fringe of colour. | 7 | 0.5 | 0.96 | 0.22 | 1 | `rgba(185,224,255,0.24)` |
| `crystal` | Crystal | The centre stays clear while the steep bevel splits high-contrast edges into a rainbow fringe. | 0 | 0 | 1.28 | 0.82 | 1 | `rgba(255,255,255,0.01)` |
| `lens` | Magnifier | A clear 1.5× magnifier with a rounded bevel and very little colour fringing around fine detail. | 0 | 0.5 | 1.04 | 0.04 | 1.5 | `rgba(255,255,255,0)` |
| `bubble` | Bubble | A thin, rounded shell shrinks the view slightly. A pinpoint highlight and a band of colour trace the curve. | 0 | 0 | 1.38 | 0.54 | 0.94 | `rgba(255,255,255,0)` |
| `acrylic` | Acrylic | Windows-style acrylic diffuses the backdrop into broad patches of colour under a light haze. | 28 | 6 | 0.32 | 0.02 | 1 | `rgba(248,250,255,0.42)` |
| `mica` | Mica | A pale satin surface in the style of Windows 11 Mica. Only a muted wash of backdrop colour shows through. | 46 | 12 | 0.14 | 0 | 1 | `rgba(232,234,240,0.66)` |
| `fluted` | Fluted Glass | Vertical ribs stretch the backdrop into alternating bands, with a fine glint along each ridge. | 1.5 | 0.5 | 0.52 | 0.06 | 1 | `rgba(250,252,255,0.06)` |
| `water` | Water Drop | A clear drop magnifies the centre. Broad, shallow ripples bend the image across the curved surface. | 0 | 0 | 1.06 | 0.16 | 1.08 | `rgba(224,246,255,0.03)` |
| `etched` | Etched Glass | Fine sandblasted grain breaks up detail beneath a milky haze. The rim stays distinct. | 4 | 1 | 0.48 | 0.03 | 1 | `rgba(250,249,246,0.26)` |
| `dichroic` | Dichroic | A translucent pane with an iridescent rim that changes colour around the corners. | 1.5 | 0.5 | 1.04 | 0.32 | 1 | `rgba(244,241,255,0.05)` |
| `blocks` | Block Glass | The backdrop breaks into squares of softly blurred colour. A clear bevel bends the grid near the edge. | 4 | 1 | 0.66 | 0.06 | 1 | `rgba(242,249,255,0.09)` |
| `chrome` | Chrome | A cool, reflective bevel catches a sharp silver highlight on one side and falls into shadow on the other. | 0 | 0 | 0.38 | 0.01 | 1 | `rgba(219,228,238,0.16)` |
| `obsidian` | Obsidian | Glossy black glass with a faint view through the centre. A fine highlight follows the dark, raised edge. | 7 | 1.5 | 0.68 | 0.04 | 1 | `rgba(10,11,18,0.78)` |
| `rose` | Rose Glass | A soft rose tint warms the centre. The gently domed glass separates colours into a fine halo toward the rim. | 2.5 | 0.5 | 0.86 | 0.18 | 1 | `rgba(255,151,176,0.18)` |

```js
// on creation: explicit options win over the preset
const glass = new RefractGL('#card', { preset: 'frosted', radius: 24, blur: 30 });

glass.applyPreset('smoked');                     // change the material, radius 24 is kept
glass.applyPreset('lens', { zoom: 2 });          // a preset with overrides
glass.preset;                                    // 'smoked', 'lens', or null after manual changes

RefractGL.preset('ice', { blur: 10 });           // an options object, not applied
RefractGL.matchPreset(glass.getOptions());       // same as glass.preset
RefractGL.PRESETS.ios.label;                     // 'Liquid Glass · Regular'
```

`RefractGL.PRESETS` is frozen. Each preset is `{ id, label, name, description, options }`: `label` and `description` are display text for a UI (replace them to localise it), `name` is the stable English name. The `preset` key works wherever options are accepted: in the constructor, `setOptions`, `animate`, `RefractGL.defaults` and the `options` block of a `.json` file. An unknown name in options does not break rendering: the key is skipped with an `invalid` warning.

Do not confuse this with the `presets` block of a `.json` file (see "Saving and loading settings"): that block stores your own named sets of settings, not the built-in presets.

### Distortion options in pictures

[![Six panes over a city: grain, ripples, mosaic, iridescence, bulge with chromatic shift, relief with softening](docs/distortion.jpg)](https://sellset.cyou/demo.html)

`etched` with more grain · `fluted` · `blocks` · `dichroic` · `water` with a stronger chromatic shift · `obsidian` with strong relief, a softened rim and a vignette.

### Choosing a Liquid Glass preset

Start with `ios` (Regular) for a toolbar or a card. Its tint lightens over a light backdrop and darkens over a dark one. Choose `iosClear` to keep detail in a photo or `iosTinted` to soften the background behind text.

All three use positive `refraction`. The bevel samples the image **inside** the pane and compresses it towards the rim. `zoom` controls magnification across the pane independently of that bend.

Set the bevel width separately with `thickness`. Try a narrower bevel on small controls to leave room for the flat centre. The draggable lens in the demo starts with `{ preset: 'ios', thickness: 22 }`.

## Options

Defaults live in `RefractGL.DEFAULTS`. Shared overrides for new instances: `RefractGL.defaults.blur = 10`.

### Shape

| Option | Default | Range | What it does |
|---|---|---|---|
| `radius` | `'auto'` | `'auto'` or 0…400 px | Corner radius. `'auto'` takes `border-radius` from CSS: the glass has a single radius, so the largest of the four corners is used (percentages are relative to the shorter side; for elliptical corners the first value is used). A number also sets the host's `border-radius`, so text, focus ring and shadow match the glass |
| `thickness` | `24` | 0…120 px | Bevel width: the band near the edge where the surface curves and refracts |
| `bevelCurve` | `4` | 1…8 | Bevel profile: 1 is a straight chamfer, 2 an arc, 4 and above a flat centre with a steep edge |

### Optics

| Option | Default | Range | What it does |
|---|---|---|---|
| `refraction` | `1` | −3…3 | Multiplier of the refraction offset. 0 gives flat glass. Above zero, the rim samples the backdrop from inside the element, so the bevel compresses the content under the pane towards the rim (the Liquid Glass presets). Below zero, it samples from outside the shape |
| `ior` | `1.5` | 1…2.5 | Index of refraction (glass is about 1.5, water 1.33) |
| `dispersion` | `0.35` | 0…1 | Chromatic dispersion: a different index of refraction for R, G and B |
| `zoom` | `1` | 0.5…2 | Magnification of the backdrop under the glass (above 1 gives a magnifier) |

### Blur

| Option | Default | Range | What it does |
|---|---|---|---|
| `blur` | `6` | 0…64 px | Blur in the flat centre |
| `edgeBlur` | `1.5` | 0…64 px | Blur on the bevel. `edgeBlur < blur` gives a sharp lens at the rim and a frosted centre |
| `blurFalloff` | `1.5` | 0.25…4 | Width of the rim-to-centre transition, in bevel widths |

### Colour

| Option | Default | Range | What it does |
|---|---|---|---|
| `tint` | `'rgba(255,255,255,0.08)'` | CSS colour or `[r, g, b, a]` | Tint. The alpha sets the density. The tint fades out across the bevel, so the rim stays clear |
| `saturation` | `1.25` | 0…3 | Saturation of the backdrop under the glass |
| `brightness` | `1.03` | 0…2 | Brightness (for panes over a dark backdrop try 0.6–0.9) |
| `contrast` | `1` | 0…2 | Contrast of the backdrop under the glass |
| `hue` | `0` | −180…180° | Hue shift |
| `opacity` | `1` | 0…1 | Opacity of the whole glass layer. At `0` the pane is not drawn and costs no GPU time |
| `vibrancy` | `0` | 0…1 | Vibrancy: the tint changes only lightness and the backdrop keeps its colour |
| `adaptive` | `0` | 0…1 | How closely tint lightness follows the backdrop. Regular and Tinted both use adaptive tinting |

### Light

| Option | Default | Range | What it does |
|---|---|---|---|
| `specular` | `0.9` | 0…2 | Strength of the narrow directional highlight on the bevel |
| `shininess` | `60` | 8…256 | Highlight sharpness: higher means smaller and sharper |
| `lightAngle` | `125` | 0…360° | Direction to the light: 0° is right, 90° is up |
| `lightColor` | `'#ffffff'` | CSS colour | Colour of highlights, rim and reflection |
| `bounce` | `0.4` | 0…1 | Bounce highlight on the opposite side |
| `fresnel` | `0.8` | 0…2 | Fresnel reflection on the bevels |
| `rim` | `0.5` | 0…2 | Rim light brightness |
| `rimWidth` | `1.1` | 0.5…6 px | Rim width |
| `rimFocus` | `0.78` | 0…1 | Rim directionality: 0 glows along the whole outline, 1 only on the light side |
| `edgeLine` | `0` | 0…1 | A thin dark line on the very edge, like tinted iOS glass |
| `edgeGlow` | `0` | 0…1 | A soft light band about 4 px wide along the inside of the outline |
| `innerShadow` | `0.07` | 0…1 | Darkening in a narrow lip just inside the edge, for tactile thickness |

### Distortion

| Option | Default | Range | What it does |
|---|---|---|---|
| `aberration` | `0` | 0…20 px | Chromatic shift of the R and B channels toward the edges of the pane, like a thick lens |
| `dome` | `0` | 0…1 | The centre of the pane swells: magnification grows toward the edge (a lens, a drop) |
| `soften` | `0` | 0…1 | The bevel averaged over a few pixels: a softer, sandblasted rim |
| `relief` | `0` | 0…1 | A light line on the side of the bevel that faces the light, a shadow on the far side |
| `grain` | `0` | 0…1 | Fine unevenness of the glass: the backdrop breaks up as behind textured glass |
| `grainScale` | `4` | 1…64 px | Size of one grain cell |
| `ripple` | `0` | 0…1 | Waves across the pane: they refract and catch the light like ribbed or water glass |
| `rippleScale` | `16` | 2…200 px | Distance between two wave crests |
| `rippleAngle` | `90` | 0…180° | Wave direction: 0° gives vertical ribs, 90° horizontal ones |
| `pixelate` | `0` | 0…64 px | The backdrop breaks into squares of this size, as behind block glass; 0 is off |
| `iridescence` | `0` | 0…1 | The rim takes a rainbow sheen where the surface turns |
| `vignette` | `0` | 0…1 | Darkening toward the edges of the pane |

`aberration`, `dome`, `soften`, `relief`, `grain`, `ripple`, `pixelate`, `iridescence` and `vignette` need the full pane shader. RefractGL compiles it the first time a pane needs it. With all nine options at zero, the pane uses the plain shader (see "Performance").

Colours accept `#rgb`, `#rgba`, `#rrggbb`, `#rrggbbaa`, `rgb()`, `rgba()`, `hsl()`, named colours and an `[r, g, b, a]` array (0–1 or 0–255).

Invalid values never break rendering: a number out of range is clamped, a non-numeric value or an unknown key is ignored. To see warnings in the console, enable `RefractGL.configure({ debug: true })`; to check values without applying them, use `RefractGL.validateOptions(obj)`, which returns `{ options, warnings }`.

### Animating options

```js
await glass.animate({ refraction: 1.4, tint: 'rgba(255,255,255,.3)' }, { duration: 300, easing: 'out' });
glass.animate({ preset: 'iosTinted' }, { duration: 400 });           // transition between presets
glass.animate({ zoom: 1.3 }, { easing: (t) => t * t });              // custom easing function
glass.stopAnimation();
```

| Parameter | Default | What it does |
|---|---|---|
| `duration` | `300` | Duration in milliseconds. `0` applies at once |
| `easing` | `'out'` | `'linear'`, `'in'`, `'out'`, `'inOut'`, `'spring'` or a function `t → t` on 0…1. The functions are available as `RefractGL.EASINGS` |
| `reducedMotion` | `'reduce'` | `'reduce'`: under `prefers-reduced-motion` values apply at once. `'ignore'`: always animate |

* Numbers and colours change smoothly. Values that cannot be blended (an unrecognised colour, for example) apply at once.
* The promise resolves to `true` when the animation reaches its end, and to `false` if a newer `animate()` took over its keys, or `stopAnimation()` or `dispose()` was called. A new call takes over only its own keys: `animate({ blur })` does not interrupt a running `refraction` animation.
* During an animation `getOptions()` returns the intermediate values. `setOptions()` on a key that is animating stops the animation of that key.
* Animation is computed in the same frame as rendering; there is no separate `requestAnimationFrame`.

### Schema for your own UI

`RefractGL.SCHEMA` describes every option: `key`, `group`, `type` (`number`, `length`, `color`), `default`, `min`, `max`, `step`, `unit`, a display `label`, the English `name` and a `hint`. `RefractGL.GROUPS` lists the groups in display order. The demo's settings panel is built entirely from the schema:

```js
for (const spec of RefractGL.SCHEMA) {
  if (spec.type !== 'number') continue;
  const input = Object.assign(document.createElement('input'), {
    type: 'range', min: spec.min, max: spec.max, step: spec.step, value: glass.getOptions()[spec.key],
  });
  input.addEventListener('input', () => glass.setOptions({ [spec.key]: +input.value }));
  panel.append(spec.label, input);
}
```

## How it works

```
 backdrop (img / video / canvas)
     │  uploaded only when it changes
     ▼
 texture + blur mip pyramid, shared by all panes
     │
     ▼
 dense atlas: panes that changed are packed side by side
     │  one instanced draw call per frame (60 floats per pane)
     ▼
 copy into a <canvas class="rgl-layer"> inside each element
     │  direct: a copy from the WebGL canvas for each pane
     │  staging: one GPU readback per frame, then 2D copies
     ▼
 the DOM stays real: clicks, focus, hover, accessibility, z-index, transform
```

* **The layer lives inside the element.** The glass is a child `<canvas>`, so it follows scrolling, `position: fixed/sticky` and `transform` animations, and stacks correctly with other elements. The host gets the `rgl-host` class (`isolation: isolate`) and `position: relative` if it was `static`.
* **The material core.** `bevelCurve` sets the profile of the bevel. With the default value of 4, the surface follows a fourth-order superellipse. Both GLSL ES 3.00 and WGSL use the surface normal and Snell’s law to refract the backdrop separately for R, G and B when dispersion is active.
* **Adaptive tint.** With `adaptive` enabled, the vertex shader samples the backdrop at five points under the pane. Their brightness guides the tint across the pane. The tint fades towards the rim.
* **Light on the bevel.** A narrow highlight follows the light direction. `bounce` controls the secondary highlight on the opposite side. A soft roll-off near white preserves detail in bright reflections.
* **One GPU context per page**, one backdrop texture, one draw call, however many panes there are.
* **Two pane shaders, the light one by default.** A pane that uses a distortion option (`aberration`, `dome`, `soften`, `relief`, `grain`, `ripple`, `pixelate`, `iridescence`, `vignette`) is drawn by the full shader, compiled on first use; everything else runs on the plain one.
* **Redraw on change only.** A pane is redrawn only when its position, size, options or backdrop change. At rest the loop sleeps: it wakes on scroll, resize, a DOM change, a CSS animation or transition, font loading and every library call, and looks for anything else 4 times a second (`fps` reads 0 meanwhile). A pane with `opacity: 0` is not drawn at all and its layer is cleared.
* **A smooth outline without a CSS clip.** The shader computes how much of each pixel lies inside the rounded rectangle. In the narrow band at the rim it averages two shading samples along the edge normal, so the highlight follows the curve through the corners.

## API

### `new RefractGL(element, options?)`

`element`: an element or a CSS selector. Calling it again on the same element replaces the previous instance.

| Method | What it does |
|---|---|
| `setOptions(partial)` | Changes some options. Values are validated and clamped to range. Returns `this` |
| `getOptions()` | All current options |
| `resetOptions()` | Back to `RefractGL.DEFAULTS`, taking `RefractGL.defaults` into account |
| `applyPreset(name, overrides?)` | Applies a material preset without touching the shape. An unknown name throws `RefractGL.Error` with code `unknown-preset`. Returns `this` |
| `preset` | Name of the preset the current options match, or `null` (read-only) |
| `animate(partial, { duration, easing, reducedMotion })` | Changes options smoothly. Returns `Promise<boolean>` |
| `stopAnimation()` | Stops the animation at the current values. Returns `this` |
| `toJSON()` | Options as a plain object (works with `JSON.stringify(glass)`) |
| `exportJSON({ pretty })` | A `.json` document with the element's options |
| `importJSON(input, { preset, merge })` | Applies a `.json` document and returns the parsed document |
| `refresh()` | Re-read size and `border-radius` (done automatically on resize) |
| `reinit(options?)` | Detach and re-attach the layer |
| `dispose()` | Remove the layer and restore the element |

### Static methods

| Method | What it does |
|---|---|
| `RefractGL.configure(config)` | Render settings (table below). Returns the resulting config |
| `RefractGL.getConfig()` | Current config |
| `RefractGL.setBackdrop(source, { dynamic, rect })` | Backdrop source for all panes |
| `RefractGL.invalidateBackdrop(rect?)` | Re-upload a static backdrop on the next frame. With `rect` (`{ x, y, width, height }` in source pixels) only that part is uploaded; calls before the frame are merged |
| `RefractGL.onBeforeFrame(fn)` | Callback before every frame; returns an unsubscribe function |
| `RefractGL.render(time?)` | Manual frame with `autoRender: false` |
| `RefractGL.on(type, fn)` / `off` | Events `mode`, `stats`, `compositor`. `on` returns an unsubscribe function |
| `RefractGL.getStats()` | FPS, CPU per frame, draw calls, mode, copy method, GPU name |
| `RefractGL.isSupported()` | `{ webgl2, webgpu }`. Probed once; safe to call as often as needed |
| `RefractGL.mode` | `'idle'`, `'pending'`, `'gpu'` or `'unsupported'` |
| `RefractGL.exportJSON(data, { pretty })` | A `.json` string from an instance, an options object or `{ options, presets, config }` |
| `RefractGL.parseJSON(input)` | Validates and parses `.json`; throws `RefractGL.Error` |
| `RefractGL.validateOptions(obj)` | `{ options, warnings }` without applying |
| `RefractGL.PRESETS` | Built-in material presets (see "Material presets") |
| `RefractGL.preset(name, overrides?)` | The preset's options object with overrides. An unknown name throws `unknown-preset` |
| `RefractGL.matchPreset(options)` | Name of the preset the options match, or `null`. Shape is ignored |
| `RefractGL.EASINGS` | Easing functions for `animate()` |
| `RefractGL.parseColor(css)` | `[r, g, b, a]` in 0–1, or `null` |
| `RefractGL.from(selector, options)` | An instance for every matching element |
| `RefractGL.instances` / `disposeAll()` | All instances, and disposing of all of them |

### Render settings: `RefractGL.configure({...})`

| Key | Default | What it does |
|---|---|---|
| `backend` | `'webgl2'` | `'webgl2'`, `'webgpu'` or `'auto'` (WebGPU first, WebGL2 on failure) |
| `compositor` | `'auto'` | How finished panes are copied into the page: `'direct'`, `'staging'` or `'auto'`. See "Firefox and performance" |
| `renderScale` | `1` | Fraction of devicePixelRatio, 0.25–2. The library never changes it on its own |
| `maxDpr` | `2` | Upper DPR limit, 0.5–4 |
| `backdropScale` | `1` | Upload scale of the backdrop, 0.1–1. 0.5 is sensible for animated canvases and video |
| `maxBackdropSize` | `4096` | Maximum side of the backdrop texture |
| `blurLevels` | `8` | Levels of the blur pyramid, 1–12 |
| `webgpuTimeout` | `4000` | How long to wait for a WebGPU adapter, ms |
| `powerPreference` | `'high-performance'` | Which GPU to ask the browser for: `'high-performance'` (discrete), `'low-power'` (integrated, saves laptop battery) or `'default'` (the browser decides). Passed to `getContext('webgl2')` and to WebGPU `requestAdapter()`, which gets no key for `'default'`. Takes effect when a context is created: changing it on a running page re-creates the renderer. The browser may ignore the hint |
| `lightFollow` | `0.85` | 0–1: how much the key light turns with the pane's position on screen. `0` pins it to the material's `lightAngle` |
| `autoRender` | `true` | `false`: you call frames yourself with `RefractGL.render()` |
| `statsInterval` | `1000` | Period of the `stats` event, ms |
| `injectStyles` | `true` | Insert the library's `<style>`. With `false`, put `RefractGL.cssText` into your own CSS |
| `nonce` | `null` | CSP nonce for the inserted `<style>` |
| `debug` | `false` | Console warnings about invalid options |

### Events

```js
RefractGL.on('mode', ({ mode, backend, reason, previous }) => { /* 'gpu' | 'unsupported' | … */ });
RefractGL.on('stats', (s) => console.log(s.fps, s.cpuMs, s.compositor, s.gpu));
RefractGL.on('compositor', ({ compositor, reason }) => { /* auto mode switched to 'staging' */ });
```

## Saving and loading settings

### Format

```json
{
  "format": "refractgl",
  "version": 2,
  "presets": {
    "command": { "radius": "auto", "thickness": 18, "blur": 3, "dispersion": 0.5, "tint": "rgba(255,255,255,0.1)" },
    "dock":    { "radius": "auto", "thickness": 22, "blur": 8, "brightness": 0.95 }
  },
  "config": { "backend": "webgl2", "compositor": "auto", "renderScale": 1, "maxDpr": 2, "lightFollow": 0.85 }
}
```

* `options`: settings of one element. `presets`: named sets. `config`: portable render settings (`backend`, `compositor`, `renderScale`, `maxDpr`, `lightFollow`). Any of the three blocks can be omitted.
* `version` is the version of the file format (`RefractGL.FORMAT_VERSION`), not of the library.
* A bare options object without the wrapper is accepted too: `{ "blur": 4, "tint": "#ffffff22" }`.
* Exporting an instance writes all 42 options, so the file does not depend on default values that may change later. An options object is exported as is, validated keys only.

### API

```js
// One element
const json = glass.exportJSON();                 // { format, version, options }
glass.importJSON(json);                          // merge with the current options
glass.importJSON(json, { merge: false });        // reset everything missing from the file to defaults

// Several elements and render settings
const file = RefractGL.exportJSON({
  presets: { toolbar: toolbarGlass, card: cardGlass },   // instances or options objects
  config: RefractGL.getConfig(),                       // only portable keys go into the file
});
const doc = RefractGL.parseJSON(await blob.text());
toolbarGlass.setOptions(doc.presets.toolbar);
if (doc.config) RefractGL.configure(doc.config);
cardGlass.importJSON(doc, { preset: 'card' });         // pick a preset by name

// Download
const a = Object.assign(document.createElement('a'), {
  href: URL.createObjectURL(new Blob([file], { type: 'application/json' })),
  download: 'refractgl-settings.json',
});
a.click();
```

### Errors and warnings

`parseJSON` and `importJSON` throw `RefractGL.Error` with a `code` field:

| `code` | When |
|---|---|
| `invalid-json` | The text does not parse as JSON |
| `invalid-format` | Not an object, a foreign `format` or an invalid `version` |
| `unsupported-version` | The file uses a newer version of the format |
| `empty` | The file has no known settings |
| `preset-missing` | `importJSON` on a file with several presets without `{ preset }`, or with a name that does not exist |
| `unknown-preset` | `applyPreset(name)` or `RefractGL.preset(name)` with a name missing from `RefractGL.PRESETS` |

Everything that can be saved is applied. The rest is described in `doc.warnings`: an array of `{ key, code, message }`, where `code` is `clamped` (value clamped to range), `invalid` (wrong type) or `unknown` (unknown key).

## Backdrop source

The shader refracts the pixels of a source, not arbitrary DOM: the web has no API that hands a shader the pixels under an element. So the backdrop is set explicitly.

```js
// An image. Another origin needs crossorigin="anonymous" and CORS headers
RefractGL.setBackdrop(document.querySelector('img.wallpaper'));

// Video: uploaded as it plays, in Chromium once per frame of the video
RefractGL.setBackdrop(document.querySelector('video.bg'));

// A canvas you redraw rarely (static by default)
RefractGL.setBackdrop(sceneCanvas);
drawScene(); RefractGL.invalidateBackdrop();

// A canvas animated every frame
RefractGL.configure({ backdropScale: 0.5 });     // a quarter of the pixels per upload
RefractGL.setBackdrop(sceneCanvas, { dynamic: true });

// Where the backdrop sits on screen: the box of the source element (default, honours object-fit),
// the whole viewport, or your own function
RefractGL.setBackdrop(shotCanvas, { rect: () => content.getBoundingClientRect() });
```

A DOM snapshot (html-to-image, modern-screenshot) works as a source too: capture the content once and pass `rect`, so the glass moves over it as the page scrolls.

A source with transparent pixels keeps them transparent under the glass: the pane takes the alpha of the backdrop under it.

## Performance

### What is taken care of

In Firefox, copying each pane with `drawImage(webglCanvas)` can read the entire WebGL buffer back for every pane.

* **The `staging` copy mode.** The finished frame is read from video memory once into a helper 2D canvas, and panes are copied from there. With `compositor: 'auto'` it is enabled in Firefox right away. Other browsers use `direct`, but if copying consistently takes longer than 3 ms per frame, the mode switches to `staging` and a `compositor` event fires. Quality is the same.
* **A dense atlas.** Changed panes are packed side by side; the atlas grows at once and shrinks with a delay. Only the occupied area is read back.
* **The backdrop is uploaded only when it changes.** A canvas is static by default. A video is uploaded once per frame of the video in Chromium, not once per frame of the page: at 60 Hz with a 30 fps video that is half the uploads, and half the redraws of the panes above it. A paused video that is on screen shows the frame it lands on after a seek. In Firefox, and for a video that is not on screen (`display: none` or outside the viewport), it is every frame of the page: there the frame a video serves lags the signals that announce it, and uploading by them now and then shows the frame before.
* **Two pane shaders.** Only panes that use distortion need the full shader. RefractGL compiles it on first use.
* **Fewer samples in the flat part.** Where the surface is flat and `aberration` is zero, the three colour channels share one set of backdrop samples.
* **No automatic degradation.** The library never lowers `renderScale`, turns off dispersion or falls back to CSS on its own. If a device struggles, reduce the load explicitly: `renderScale`, `maxDpr`, `backdropScale`.

**Photo changes in the demo.** Each transition frame redraws the visible backdrop and the panes above it. The demo prepares both photos at backdrop size and blends them without rescaling. The transition follows elapsed time, so slower devices show fewer steps.

### Recommendations

1. Keep the backdrop small: up to 1920 px on the long side. The glass blurs it anyway.
2. Animated canvas: `dynamic: true` and `backdropScale: 0.5`, or call `invalidateBackdrop()` only when the scene really changed.
3. On weak graphics: `renderScale: 0.75` or `maxDpr: 1.5`.
4. Large panes with a strong `blur` over video are the most expensive case: a frame upload and a blur pyramid for every frame of the video.

## Without WebGL2

There is no fallback. If a context cannot be created, `RefractGL.mode` becomes `'unsupported'`, the elements stay as your CSS made them, and nothing is drawn in the layer. To check in advance and show your own message:

```js
if (!RefractGL.isSupported().webgl2) showNotice('Turn on hardware acceleration');
RefractGL.on('mode', ({ mode }) => { if (mode === 'unsupported') showNotice('Glass is unavailable'); });
```

Context loss (laptop sleep, driver reset) is handled: the last frame stays on screen and the renderer is re-created. A renderer that has run for 5 seconds counts as started successfully and the failure counter resets, so rare losses over a long session do not add up. If failures come in a row (each new renderer fails within 5 seconds), the mode becomes `'unsupported'` after 6 attempts. If WebGPU fails, the library switches to WebGL2.

In `forced-colors: active` (Windows high contrast) the glass layer is hidden: the system enforces its own colours, and an image under the text works against them.

## Limitations

* **Only the backdrop source is refracted.** The shader does not see elements between the backdrop and the glass unless you pass a snapshot of them.
* **Glass over glass** refracts the backdrop, not the glass below.
* **Transforms:** translation and scale are supported, rotation and perspective are not (the backdrop is taken by the axis-aligned box).
* **The host background must be transparent**, or it covers the glass layer.
* **The child `<canvas class="rgl-layer">`** is inserted as the host's first child. Keep this in mind for `:first-child` and `:empty` selectors, and change the host's text inside a nested `<span>`.
* **Cross-origin sources** without CORS cannot be uploaded to a texture: there is one console warning and a neutral placeholder.
* **WebGPU** is enabled only explicitly (`backend: 'webgpu'` or `'auto'`).
* **Text on glass.** The library does not change text colour or add a base under it: clear glass over a busy photo may not give enough contrast. In the demo, the `paneLook()` function does this: it measures the backdrop under the text, sets `data-tone="light"` or `"dark"` (CSS switches the text colour), and when contrast falls short adds the weakest neutral layer to the tint at which the text passes WCAG.

## Integration

One rule: create after mounting, call `dispose()` on unmount.

### React

```jsx
import { useEffect, useRef } from 'react';
import RefractGL from './refractgl.mjs';

export function useRefractGL(options) {
  const ref = useRef(null);
  const glass = useRef(null);
  useEffect(() => {
    glass.current = new RefractGL(ref.current, options);
    return () => { glass.current.dispose(); glass.current = null; };
  }, []);
  useEffect(() => { glass.current?.setOptions(options); });
  return ref;
}
```

React 18 StrictMode mounts effects twice. That is safe: `dispose()` fully reverts the changes.

### Vue 3

```vue
<script setup>
import { ref, onMounted, onBeforeUnmount, watch } from 'vue';
import RefractGL from './refractgl.mjs';
const props = defineProps({ blur: { type: Number, default: 6 } });
const el = ref(null); let glass;
onMounted(() => { glass = new RefractGL(el.value, { blur: props.blur }); });
watch(() => props.blur, (blur) => glass?.setOptions({ blur }));
onBeforeUnmount(() => glass?.dispose());
</script>
<template><div ref="el" class="glass-card"><slot /></div></template>
```

Svelte: an action with `update` and `destroy`. Angular: a directive with `ngAfterViewInit` and `ngOnDestroy`. Web Components: `connectedCallback` and `disconnectedCallback`. With SSR (Next.js, Nuxt), import the library on the client only.

### Tauri and Electron

* **Tauri** uses the system WebView: WebView2 on Windows, WKWebView on macOS, WebKitGTK on Linux. WebGL2 is available everywhere; WebKit has no WebGPU yet, so keep `backend: 'webgl2'`. Hardware acceleration is sometimes off on WebKitGTK; the mode is then `'unsupported'`.
* **CSP:** either `RefractGL.configure({ nonce })`, or `injectStyles: false` with `RefractGL.cssText` in your CSS. For backdrops from `asset://`, allow `img-src asset: http://asset.localhost`.
* **Electron:** WebGL2 is always available, WebGPU in recent versions (`backend: 'auto'`). Do not call `app.disableHardwareAcceleration()`.
* **A transparent window** will not refract the desktop: a WebView cannot see the pixels under the window. That takes a system window effect (Mica, Acrylic, vibrancy); RefractGL works over your own backdrop inside the window.

## Demo

| The playground | The settings drawer |
|---|---|
| [![The lens over a photo, material chips above it](docs/playground.jpg)](https://sellset.cyou/demo.html) | [![Element picker, a preset picker with a description, shape sliders](docs/settings.jpg)](https://sellset.cyou/demo.html) |

![Dragging the lens across the photo: the backdrop bends through it while the tab bar's indicator follows the pointer](docs/lens.gif)

The first screen shows the photo at full brightness. The hero card behind the title and lead uses Liquid Glass · Regular (`ios`). The logo and header links sit on glass capsules. Once the page scrolls, the header turns solid and the capsules fade out.

* **The code field and the dock** are glass and refract the photo. The dock has four Unsplash photos, an upload button for your own photo and photo credits. A picked photo crossfades in (360 ms).
* **The Playground** (header link, or scroll down) shows glass in motion:
  * **The lens** starts with Liquid Glass · Regular (`ios`) and a 22 px bevel (`thickness: 22`). Drag it with a mouse or finger, or move it with the arrow keys (Shift takes bigger steps). Use the material picker above the stage to switch to Magnifier (`lens`) for 1.5× magnification. The lens keeps its relative position when the window resizes.
  * **The tab bar** has a liquid lens indicator: it follows the pointer on a spring, stretches with speed, turns clear while moving and then settles on the selected tab. Keyboard: arrow keys, Home, End.
  * **Photos change on their own:** while the Playground is on screen, the four photos take turns, 5 s each, with a 0.7 s transition. The button at the top right of the stage pauses and resumes (resuming shows the next photo at once). With `prefers-reduced-motion` or data saving (Save-Data) it starts paused, and the transition shortens to 180 ms. It waits while the Playground is off screen or the tab is hidden, and stops when you upload your own photo. Picking a photo in the dock restarts the countdown. The next photo is loaded ahead and decoded off the main thread (`createImageBitmap`), and its brightness for text contrast is computed in idle slices.
* **Text on glass adapts to the backdrop,** as in iOS: dark over a light part of the photo, light over a dark one. If the glass is too clear for text over a busy area, the demo adds the weakest neutral layer to the tint at which the text passes WCAG over the brightest (or darkest) pixel under it. This applies to the hero card and the header capsules alike. During a photo change, the check covers both pictures at once, so text stays readable mid-transition. For adaptive presets the base is fixed to a light or dark grey so contrast does not drift. The Playground lens carries no text and shows the material as is.
* **Glass settings** opens a panel: element picker (header, hero card, code field, dock, tooltip and menu, the tab bar with the autoplay button, its lens, the Playground lens), a material preset picker with descriptions (the change animates), 42 settings in groups — including the Distortion group with every parameter of the newer materials — and a Rendering group (WebGL2 or WebGPU, copy method, render scale, key light follow, FPS, CPU per frame, draw calls, GPU). Opened from the keyboard, focus moves into the panel; opened with a mouse, it stays on the button.
* **Save .json** writes the settings of all eight elements and the render settings. **Open .json** accepts such a file, a single-element file or a bare options object, and reports what was applied and what was skipped.
* **Photo credits and tooltips** are anchored to their buttons: on scroll they move with the dock instead of staying put.
* With `prefers-reduced-transparency` and `prefers-contrast: more` the glass becomes dense and dark; with `prefers-reduced-motion` animations are off and the photo change starts paused.
* `window.refractglDemo` exposes the instances and state in DevTools: `autoplay(true | false)` turns the photo change on and off, `photo()` returns the index of the current photo.
* Photos by Unsplash contributors, used under the [Unsplash License](https://unsplash.com/license) and loaded from `images.unsplash.com`.

## Licence

[MIT](LICENSE).
