# Animation Class — Usage Guide (WBT Template)

This guide explains how to use the **`Animation`** class (GSAP + jQuery) to set up and run simple, data‑driven animations in your course pages. It’s designed for **HTML authors**: you wire behavior through `data-` attributes and optional CSS classes; JavaScript drives the rest.

> **Tech stack**: jQuery, GSAP 3.x.  
> **A11y**: Respects `prefers-reduced-motion`, toggles `aria-hidden` / focusability on fades, and exposes simple hooks.

---

## Quick Start

1) **Include dependencies** (GSAP + jQuery) and your class script:
```html
<script src="https://code.jquery.com/jquery-3.7.1.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/gsap.min.js"></script>
<script src="path/to/Animation.js"></script>
```

2) **Markup** your target elements with `.animateMe` and a JSON `data-animation` (array of steps). Optionally specify a pane container with `data-animationpane` (defaults to `#courseWindow`).

```html
<div id="hero"
     class="animateMe"
     data-animationpane="#courseWindow"
     data-transformorigin="center"
     data-animation='[
       { "type": "slideInRight fadeIn", "duration": 0.8, "delay": 0.1, "ease": "power2.out",
         "sFunction": "onHeroStart", "eFunction": "onHeroEnd", "chain": "#cta" },
       { "type": "slideOutLeft fadeOut", "duration": 0.6, "ease": "power1.in" }
     ]'>
  Hello!
</div>

<div id="cta"
     class="animateMe"
     data-animation='[
       { "type": "fadeIn", "duration": 0.5 },
       { "type": "slideRight", "duration": 0.6, "moveFactor": 0.5 }
     ]'>
  <button>Start</button>
</div>
```

3) **Initialize** and play:
```html
<script>
  // MotionPrefs + A11yUtils are expected globals the class integrates with.
  // Example minimal shims (optional if you already have them):
  window.MotionPrefs = { isReduced: () => window.matchMedia('(prefers-reduced-motion: reduce)').matches };
  window.A11yUtils  = { setHidden: ($el, hidden) => $el.attr('aria-hidden', hidden ? 'true' : null) };

  const anim = new Animation(/* course? */);
  // Step 1: position & prime elements
  anim.initAnimations();

  // Step 2: run a step (default = step index stored as data-nextstep, initially 0)
  anim.playAnimation('#hero');
</script>
```

---

## Concepts

### Animation steps (JSON)
Each `.animateMe` element reads `data-animation` as a **JSON array of steps**. Each step is an object with fields that describe *what to do*. The class stores and auto‑cycles the **next step index** per element in `data-nextstep`.

**Common fields**:
- `type` — A space‑separated string describing the motion:  
  - **Entrance / Exit**: `slideInRight`, `slideInLeft`, `slideInUp`, `slideInDown`, `slideOutRight`, `slideOutLeft`, `slideOutUp`, `slideOutDown`  
  - **Partial slides inside pane**: `slideRight`, `slideLeft`, `slideDown`, `slideUp` (use `moveFactor`)  
  - **Fades**: `fadeIn`, `fadeOut`  
  - **Transforms**: `scale` (use `sAmount`), `rotate` (use `rAmount`)  
  - **Go to element**: `goto` (use `gotoTarget` + `moveFactor`)
- `duration` — Seconds (default `1`)
- `delay` — Seconds (default `0`)
- `ease` — Any GSAP ease (default `power1.out`)
- `moveFactor` — `0..1` interpolation for *partial* slides and `goto`
- `sAmount` — Scale amount (for `scale`), e.g. `1.2`
- `rAmount` — Rotation delta in degrees (for `rotate`), e.g. `90`
- `gotoTarget` — CSS selector to move toward (for `goto`)
- `sFunction` — Global function name to call at **start**
- `eFunction` — Global function name to call at **end**
- `chain` — A CSS selector (or jQuery object) to animate **next**

> Steps run using **current position** as a baseline. The class saves a **home/origin** position per element the first time it’s initialized and uses it for slide math.

### Pane and transform origin
- `data-animationpane="#courseWindow"` tells the class which container is the logical “viewport” used to compute off‑screen positions and boundaries.
- `data-transformorigin="top-left|center|bottom-right|..."` (default `center`) controls scale/rotate pivot. The class converts names to CSS percentages (e.g., `center` → `50% 50%`).

### Start at the right place
On init, the class sets elements to an appropriate **starting pose** based on the **first step**:
- For `slideInRight` it parks the element to the **left** of the pane; for `slideInLeft` it parks to the **right**; `slideInUp` starts below; `slideInDown` starts above.
- If the first step includes `fadeIn`, the element starts at `opacity: 0` (and `aria-hidden=true`).

---

## API Summary

```js
const anim = new Animation(course);

anim.initAnimations();             // Scan .animateMe, store origins, park slide-ins, mark hidden if needed
anim.playAnimation(target, idx?);  // Play element's step; idx overrides data-nextstep
anim.pauseAll();                   // Pause the global GSAP timeline
anim.resumeAll();                  // Resume the global GSAP timeline
anim.resetToOrigin(target);        // Instantly restore saved origin x/y/scale/rotation/opacity
```

**Parameters**:
- `target` — CSS selector string or jQuery element.
- `idx` — Optional step index (number). If omitted, uses `data-nextstep` (auto‑advanced each play).

---

## Hooks (Start / End) & Chaining

- **Start hook**: `"sFunction": "onStartName"` → calls `window.onStartName(el_id)` at tween start (or immediately in reduced‑motion mode).
- **End hook**: `"eFunction": "onEndName"` → calls `window.onEndName(el_id)` after tween completes (or immediately in reduced‑motion mode).
- **Chaining**: `"chain": "#otherElement"` → automatically calls `anim.playAnimation('#otherElement')` on completion.

> Hooks are looked up on `window` by name. Implement them as plain functions:
```js
function onHeroStart(){ console.log('Hero started'); }
function onHeroEnd(){ console.log('Hero finished'); }
```

---

## Supported Types (Details)

### Slide **In** (from off‑pane → home)
- `slideInRight`, `slideInLeft`, `slideInUp`, `slideInDown`  
The class calculates an off‑pane start pose (based on pane size and element size) and animates back to the element’s saved **home** position.

### Slide **Out** (home → off‑pane)
- `slideOutRight`, `slideOutLeft`, `slideOutUp`, `slideOutDown`  
Moves entirely beyond the pane edge. Works with current scale and transform origin.

### Partial Slides (within pane)
- `slideRight`, `slideLeft`, `slideDown`, `slideUp` with `moveFactor` (`0..1`)  
E.g., `slideRight + moveFactor: 0.5` moves halfway to the maximum right position inside the pane.

### Fade
- `fadeIn` sets target opacity **to `1`** (starts at `0` on first step).  
- `fadeOut` sets target opacity **to `0`** (aria-hidden is toggled accordingly).

### Scale / Rotate
- `scale` with `sAmount` (e.g. `1.25`) — scale is persisted as the new “home scale” for subsequent steps.
- `rotate` with `rAmount` (degrees) — rotation is **relative** to the current rotation value.

### Go To Element
- `goto` with `gotoTarget: "#selector"` and `moveFactor`  
Interpolates from the current position **toward** the target element’s top-left (within the same pane).

---

## Accessibility & Motion

- Honors OS/user **`prefers-reduced-motion`**: animations **jump** instantly to the final state, but **start/end hooks still fire**, chaining still works, and visibility is updated.
- When an animation ends with `opacity <= 0`, the class sets `aria-hidden="true"` and removes focusability; on show it restores focusability and removes `aria-hidden` (via `A11yUtils.setHidden`).

---

## Data Attributes (per element)

- `data-animation` — **Required** JSON array of step objects.
- `data-animationpane` — Pane selector (default `#courseWindow`).
- `data-transformorigin` — e.g., `center`, `top-left`, `bottom-right`, etc.
- *(internal)* `data-origposition` — Saved at init (x, y relative to pane, and scale).
- *(internal)* `data-nextstep` — Next step index (auto‑advanced per play).

---

## Example: Two-Step Entrance, then Exit

```html
<div id="banner" class="animateMe"
     data-animationpane="#courseWindow"
     data-transformorigin="bottom-center"
     data-animation='[
       { "type": "slideInDown fadeIn", "duration": 0.8, "ease": "power2.out",
         "sFunction": "bannerStart" },
       { "type": "slideOutUp fadeOut", "duration": 0.6, "ease": "power1.in",
         "eFunction": "bannerDone" }
     ]'>
  Welcome!
</div>

<script>
function bannerStart(){ console.log('Banner in'); }
function bannerDone(){ console.log('Banner out'); }

const anim = new Animation();
anim.initAnimations();

// Run step 0
anim.playAnimation('#banner');

// Later, run step 1 (or just call playAnimation again to auto-advance)
setTimeout(() => anim.playAnimation('#banner', 1), 1500);
</script>
```

---

## Troubleshooting

- **Element doesn’t move**: Ensure GSAP is loaded and `data-animation` parses as valid JSON. Use single quotes around the attribute and plain quotes inside JSON.
- **Starts from wrong position**: The first step determines off‑pane parking (for slideIn). Make sure you call `initAnimations()` after layout is ready and the element is in its real spot.
- **Nothing happens in some environments**: Check `prefers-reduced-motion`—in reduced mode, the class jumps to the end pose (by design).
- **Chaining doesn’t fire**: Confirm the chained selector points to another `.animateMe` with a valid `data-animation`.
- **Transform origin** not taking effect? Verify `data-transformorigin` matches one of: `top-left`, `top`, `top-center`, `top-right`, `left`, `center-left`, `center`, `right`, `center-right`, `bottom-left`, `bottom`, `bottom-center`, `bottom-right`.

---

## Reference: Methods

### `initAnimations()`
- Scans `.animateMe`, computes pane bounds and element origins, sets initial pose for first step, and stores `data-origposition`. Adds visibility and A11y flags as needed.

### `playAnimation(target, stepIndex = null)`
- Reads the next (or explicit) step for `target`, builds GSAP vars, runs hooks and tween. Auto‑advances `data-nextstep`.

### `resetToOrigin(target)`
- Instantly restore x/y/scale/rotation/opacity to saved origin pose (from `data-origposition`).

### `pauseAll() / resumeAll()`
- Pauses/resumes the **global** GSAP timeline.

---

## License / Notes

- This guide documents a project‑specific class; adjust selectors/paths as needed.
- GSAP is © GreenSock; follow its license for your project.
- jQuery is MIT‑licensed.

