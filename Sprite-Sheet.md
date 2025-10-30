# SpriteSheet Class — Usage Guide

A lightweight ES6 class for sprite sheet playback with two render modes:
- **Canvas mode** (default) draws on a `<canvas>` with `drawImage`.
- **CSS mode** uses `background-position` on a DOM element (no canvas required).

This guide covers initialization, control methods, frame ranges, looping, ping‑pong, and helpful patterns for dynamic UIs.

---

## 1) Installation

Include the `SpriteSheet` class in your project (e.g., `core/js/core.js`). Make sure the image asset is reachable (same origin or proper CORS).

```html
<script src="core/js/core.js"></script>
```

> This guide assumes the class definition you already have from our conversation.

---

## 2) Quick Start

### Canvas Mode
```html
<canvas id="player"></canvas>
<script type="module">
  const ss = new SpriteSheet({
    src: 'runner.png',
    frameWidth: 64,
    frameHeight: 64,
    fps: 12,       // frames per second
    loop: true,    // loop playback
    pingPong: false
  });

  await ss.init('#player'); // or pass the canvas element
  ss.play();
</script>
```

### CSS Mode (no canvas)
```html
<div id="runner" style="width:64px;height:64px;image-rendering:pixelated"></div>
<script type="module">
  const cssAnim = new SpriteSheet({
    src: 'runner.png',
    frameWidth: 64,
    frameHeight: 64,
    fps: 12,
    loop: true,
    mode: 'css'    // important
  });

  await cssAnim.init('#runner'); // or pass the element
  cssAnim.play();
</script>
```

> Omit `columns`/`frames` to auto-detect from image width/height and frame sizes. If provided, they override auto-detection.

---

## 3) Initialization Options

```ts
new SpriteSheet({
  src: string,            // required - image URL
  frameWidth: number,     // required - width of one frame (px)
  frameHeight: number,    // required - height of one frame (px)
  frames?: number,        // total frames (auto if omitted)
  columns?: number,       // frames per row (auto if omitted)
  fps?: number = 12,      // playback speed
  loop?: boolean = true,  // loop playback
  pingPong?: boolean = false,   // A→B→A bouncing
  startFrame?: number = 0, // inclusive
  endFrame?: number,       // inclusive (auto set to frames-1)
  onComplete?: (inst)=>void, // called when non-looping run finishes
  onLoop?: (inst)=>void,      // called every time a loop completes
  mode?: 'canvas' | 'css' = 'canvas'
})
```

**Init signature**
```ts
await ss.init(target: string | HTMLCanvasElement | HTMLElement): Promise<SpriteSheet>
```

- In **canvas** mode, `target` must be a `<canvas>`.
- In **css** mode, `target` can be any element; the class sets the `background-image` and size.

---

## 4) Control Methods

```ts
ss.play(): void
ss.pause(): void
ss.stop(): void                       // pauses and (by default) resets to startFrame
ss.gotoFrame(index: number, opts?): void
ss.setFPS(fps: number): void
ss.setRange(start: number, end: number): void
ss.setLoop(loop: boolean, pingPong?: boolean): void
```

**Details**

- **play() / pause() / stop()**
  - `play()` starts requestAnimationFrame loop.
  - `pause()` halts on the current frame.
  - `stop()` pauses and re-renders (some implementations reset to `startFrame`; see §8 if you prefer to keep current frame).

- **gotoFrame(i, { render = true })**
  - Immediately jump to a frame **within the active range**.
  - If you’ve called `setRange(4, 6)`, a `gotoFrame(0)` will **clamp to 4**.

- **setFPS(n)**
  - Changes speed on the fly. (Minimum of 1 FPS is enforced.)

- **setRange(start, end)**
  - Sets **inclusive** range and jumps to `start`. Useful to switch “clips” (e.g., idle 0–7, run 8–15).

- **setLoop(loop, pingPong)**
  - Enable/disable looping and ping‑pong behavior.

---

## 5) Example: Switching Clips

```js
// idle clip: frames 0–7
ss.setRange(0, 7); ss.play();

// later, run clip: frames 8–15
ss.setRange(8, 15);

// pause on a specific frame inside current range
ss.pause();
ss.gotoFrame(10);
```

> Want a seamless change that **doesn’t** snap to the range start? See §8 to tweak `setRange` to skip the snap.

---

## 6) CSS Mode Notes

- The class updates `element.style.backgroundPosition = "-sxpx -sypx"` each frame.
- Ensure the element has `width` and `height` equal to one frame.
- For crisp pixel art:
  ```css
  #runner { image-rendering: pixelated; }
  ```
- If your app replaces DOM fragments (e.g., AJAX load of pages), you can **rebind** without reloading:
  ```js
  // optional helper (add once to class)
  SpriteSheet.prototype.rebind = function (target) {
    this._el = (target instanceof HTMLElement) ? target : document.querySelector(target);
    if (!this._el) throw new Error('SpriteSheet rebind: target not found');
  };

  // after the element is reinserted:
  ss.rebind('#runner');
  ss.play();
  ```

---

## 7) Init From an Atlas (Optional)

If you exported an `*-atlas.json`, load it and pass values to the class:

```js
const atlas = await fetch('runner-atlas.json').then(r => r.json());
const ss = new SpriteSheet({
  src: atlas.image, frameWidth: atlas.frameWidth, frameHeight: atlas.frameHeight,
  columns: atlas.columns, frames: atlas.frames, fps: 12, loop: true
});
await ss.init('#runner');
ss.play();
```

You can also add a helper:
```js
SpriteSheet.fromAtlas = async function (target, url, opts = {}) {
  const a = await fetch(url).then(r => r.json());
  const ss = new SpriteSheet({
    src: a.image, frameWidth: a.frameWidth, frameHeight: a.frameHeight,
    columns: a.columns, frames: a.frames, ...opts
  });
  await ss.init(target);
  return ss;
};
```

---

## 8) Behavior Tweaks (Optional)

**Keep current frame on stop**
```js
// default might reset to startFrame; change to keep current
SpriteSheet.prototype.stop = function () {
  this.pause();
  this._dir = 1;
  this._renderFrame(this._current);
};
```

**Allow jumping outside the active range**
```js
SpriteSheet.prototype.gotoFrameAbsolute = function (i, { render = true } = {}) {
  this._current = Math.max(0, Math.min(this.totalFrames - 1, i));
  if (render) this._renderFrame(this._current);
};
```

**Avoid snapping to range start**
```js
SpriteSheet.prototype.setRange = function (start, end, { snap = true } = {}) {
  this.startFrame = Math.max(0, Math.min(this.totalFrames - 1, start));
  this.endFrame   = Math.max(0, Math.min(this.totalFrames - 1, end));
  if (this.startFrame > this.endFrame) [this.startFrame, this.endFrame] = [this.endFrame, this.startFrame];
  if (snap || this._current < this.startFrame || this._current > this.endFrame) {
    this.gotoFrame(this.startFrame);
  }
};
```

---

## 9) Troubleshooting

- **“Cannot read properties of null (reading 'style')”** (CSS mode): you called a control method before `await init(...)` finished, or the DOM node was replaced. Re‑`init` or `rebind` the element before controlling.
- **`gotoFrame(0)` doesn’t show frame 0**: you’ve set a range (e.g., 4–6). Either widen the range or use `gotoFrameAbsolute(0)` from §8.
- **Nothing draws in canvas**: ensure the `<canvas>` is present and not hidden by CSS; check that the image URL resolves.
- **Timing looks off**: verify `fps`, avoid running multiple rAF loops on the same instance (don’t double‑`play()` without `pause()`/`stop()`).
- **CORS errors**: serve images from same origin or allow cross-origin with appropriate headers.

---

## 10) Minimal Control Snippets (CSS mode)

```js
let runner;
(async () => {
  runner = new SpriteSheet({ src:'runner.png', frameWidth:64, frameHeight:64, fps:12, loop:true, mode:'css' });
  await runner.init('#runner');
  runner.play();
})();

// later
runner.pause();
runner.gotoFrame(7);
runner.setFPS(20);
runner.setRange(8, 15);
runner.play();
```

---

## 11) API Summary

- **Lifecycle**: `new SpriteSheet(opts)` → `await init(target)` → `play()` / `pause()` / `stop()` → `destroy()` (optional)
- **Navigation**: `gotoFrame(i)`, `setRange(a,b)`, `setLoop(loop, pingPong)`, `setFPS(n)`
- **Events**: `onComplete`, `onLoop`
- **Modes**: `mode: 'canvas' | 'css'`

That’s it—drop it in and animate!
