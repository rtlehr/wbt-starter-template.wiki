# Parallax Class — Usage Guide

A lightweight ES6 class (with jQuery helpers) that renders **mouse** and/or **scroll**-driven parallax using GPU-accelerated transforms. It follows the same class style as your WBT framework and includes accessibility (respects `prefers-reduced-motion`) plus runtime enable/disable.

---

## 1) Installation

Place the `Parallax` class (from our code snippet) in your project, e.g. `core/js/parallax.js`, then load it **after** jQuery:

```html
<script src="https://code.jquery.com/jquery-3.7.1.min.js"></script>
<script src="core/js/parallax.js"></script>
```

Optional CSS (recommended):

```css
.parallax-scene {
  position: relative;
  overflow: hidden;
}

.parallax-layer {
  position: absolute;
  top: 0; left: 0;
  width: 100%;
  height: 100%;
  will-change: transform;
  transform: translate3d(0,0,0);
  pointer-events: none;
}
```

---

## 2) Quick Start (Mouse Parallax)

```html
<div id="hero" class="parallax-scene" style="width:100%;height:400px;"></div>

<script>
  const par = new Parallax(null, {
    mouse: true,            // respond to mouse/touch move
    scroll: false,          // add scroll later if desired
    strength: { mouse: 50, scroll: 0.3 },
    clampPx: 140,           // max pixels per-axis
    center: 'center'        // background positioning hint for auto layers
  });

  (async () => {
    await par.init('#hero'); // bind to the container

    // Add layers: smaller depth => **closer** => more movement
    par.addLayer({ src: 'images/fg-bubbles.png', depth: 0.0, speed: 1.0, className: 'fg' });
    par.addLayer({ src: 'images/mid-hills.png',  depth: 0.8, speed: 1.0, className: 'mid' });
    par.addLayer({ src: 'images/bg-sky.png',     depth: 2.0, speed: 1.0, className: 'bg' });
  })();
</script>
```

> Each `addLayer` can accept either an **image URL** (auto-created DIV with `background-image`) or an **existing element** (HTMLElement/jQuery), which will be positioned and transformed.

---

## 3) Options

```ts
new Parallax(course?: any, {
  mouse?: boolean = true,        // enable pointer-driven parallax
  scroll?: boolean = false,      // enable scroll-driven parallax
  strength?: {                   // global movement multipliers
    mouse: number = 40,
    scroll: number = 0.25
  },
  clampPx?: number = 120,        // clamp final translate per axis
  center?: 'center'|'top-left' = 'center' // governs background sizing/position for auto layers
})
```

### `init(container)`
```ts
await par.init(container: string | HTMLElement | jQuery) : Promise<this>
```
- Binds event handlers and starts the rAF loop.
- The container gets positioning (`relative` if `static`) and `overflow:hidden`.

### `addLayer({...})`
```ts
par.addLayer({
  src: string | HTMLElement | jQuery,   // image URL or existing element
  depth?: number = 1,                    // 0 = nearest (moves most), larger = farther (moves less)
  speed?: number = 1,                    // per-layer multiplier
  size?: { w:number, h:number } | null,  // optional explicit size
  className?: string = ''                // optional class on auto-created div
})
```
- **Depth mapping**: movement factor ≈ `1 / (1 + depth) * speed`.

---

## 4) Controls & Runtime API

```ts
par.setEnabled(on: boolean): void        // freeze/resume (keeps DOM)
par.setReduceMotion(on: boolean): void   // override reduced motion behavior
par.setStrength({mouse?, scroll?}): void // adjust movement multipliers
par.destroy({ removeLayers?: boolean }): void // remove handlers; optional layer cleanup
```

**Notes**
- When disabled (`setEnabled(false)`), layers snap back to neutral `translate3d(0,0,0)`.
- `destroy({ removeLayers:true })` will also remove injected layer elements from the DOM.

---

## 5) Scroll Parallax

Add vertical parallax tied to container position in the viewport:

```js
const par = new Parallax(null, { mouse: true, scroll: true, strength: { mouse: 40, scroll: 0.2 } });
await par.init('#hero');
par.addLayer({ src: 'images/clouds.png',    depth: 1.6 });
par.addLayer({ src: 'images/mountains.png', depth: 0.9 });
```

Scroll effect is based on the container’s center vs. the viewport center (normalized), scaled by `strength.scroll` and per-layer depth/speed.

---

## 6) Using Existing Elements as Layers

If you prefer authoring layers in HTML (e.g., image tags), you can pass the node to `addLayer`:

```html
<div id="hero" class="parallax-scene">
  <img id="ship"  src="images/ship.png"  class="parallax-layer" />
  <img id="waves" src="images/waves.png" class="parallax-layer" />
</div>
<script>
  const par = new Parallax();
  await par.init('#hero');
  par.addLayer({ src: document.getElementById('ship'),  depth: 0.1 });
  par.addLayer({ src: $('#waves'),                      depth: 0.5 });
</script>
```

For `<img>` layers, consider:
```css
.parallax-layer img,
.parallax-layer { object-fit: cover; width:100%; height:100%; }
```

---

## 7) Accessibility & Performance

- Respects `prefers-reduced-motion`; you can also force it:
  ```js
  par.setReduceMotion(true);
  ```
- Uses a single `requestAnimationFrame` loop and `translate3d` for GPU acceleration.
- `touchAction: 'none'` on the container improves pointer smoothness; remove if you need native scrolling in that element.

---

## 8) Integration Patterns (WBT Lifecycle)

Typical flow with your framework hooks:
```js
let par;

async function pageLoadedFunction() {
  par = new Parallax(null, { mouse:true, scroll:false });
  await par.init('#hero');
  par.addLayer({ src:'images/fg.png', depth:0.2 });
  par.addLayer({ src:'images/bg.png', depth:1.4 });
}

function finishedMovingOut() {
  if (par) { par.destroy({ removeLayers: true }); par = null; }
}
```

If your content panel is reloaded via AJAX, ensure `init` is called after the new DOM exists.

---

## 9) Troubleshooting

- **Layers not moving**: confirm `await par.init('#hero')` finished and that `par.setEnabled(true)`.
- **Jitter or excessive movement**: lower `strength.mouse` / `strength.scroll`, or increase `depth` for far layers.
- **Pointer feels inverted**: swap signs in `_tick()` or invert only X/Y for the desired direction.
- **Container scroll conflicts**: remove `touchAction: 'none'` if you need native scroll gestures in the container.
- **Reduced-motion users**: layers will remain static; you can selectively enable only slow scroll parallax if desired.

---

## 10) API Snapshot

- **Lifecycle**: `new Parallax(opts)` → `await init(container)` → `addLayer(...)` (repeat) → `setEnabled(...)` / `setStrength(...)` → `destroy(...)`
- **Movement model**: movement ≈ `(1/(1+depth)) * speed * strength * input`
- **Inputs**: mouse/touch position within container; optional scroll displacement.
- **A11y**: `prefers-reduced-motion` respected; `setReduceMotion` available.

---

## 11) Minimal Example (copy/paste)

```html
<div id="hero" class="parallax-scene" style="height:420px;"></div>
<script>
  (async () => {
    const par = new Parallax(null, { mouse:true, scroll:false, strength:{mouse:48,scroll:0.2} });
    await par.init('#hero');
    par.addLayer({ src:'img/layer-near.png', depth:0.1 });
    par.addLayer({ src:'img/layer-mid.png',  depth:0.8 });
    par.addLayer({ src:'img/layer-far.png',  depth:2.0 });
  })();
</script>
```
