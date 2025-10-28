# Animation System Guide

This doc explains how to use the animation utilities for your WBT pages using jQuery + CSS transforms. It covers the classes, data-attributes, and initialization flow.

---

## Overview

- Add the class `animateMe` to any element you want to animate.
- Use one **“slide in”** class to set the element’s **starting** position.
- (Optionally) use one **“slide out”** class to set the element’s **ending** position.
- (Optionally) use `fadeIn` or `fadeOut` to control **opacity** during the animation.
- The system computes the start and end offsets **relative to the container** (defaults to `#courseWindow`), sets the start state, and animates to the end state using **CSS `transform: translate(...)`** and `opacity`.

---

## Required CSS

```css
/* Smooth, GPU-friendly transitions */
.animatable {
  will-change: transform, opacity;
  transform: translate(0, 0);
  transition: transform 600ms ease, opacity 600ms ease;
}

@media (prefers-reduced-motion: reduce) {
  .animatable { transition: none; }
}
```

> The class adds `transition`; JS toggles the end state. The JS will also apply `position: relative` to animated elements if they were `position: static`, so they behave predictably.

---

## Initialization

Call these from your page/controller after the content is in the DOM (e.g., after AJAX load):

```js
// Create and init once
const animation = new Animation(course, /* pageInfo? */ null);
animation.init();

// After the page fragment is injected into #currentPage (or your target),
// compute start/target and set up attributes:
animation.setUpAnimation();

// Then play one or more animations by element id (without the #)
animation.playAnimation('animated');          // plays #animated
// or chain via data attributes (see below)
```

> On mobile/phone (your `mqPhone` check), `setUpAnimation()` / `playAnimation()` may be no-ops to respect small screens and a11y decisions. That’s expected.

---

## Classes

Apply these **to the element** along with `animateMe`.

### Slide In (set **starting** position)
- `slideInBottom` – starts below the container, animates **up** into place.
- `slideInRight`  – starts to the right, animates **left** into place.
- `slideInTop`    – starts above, animates **down** into place.
- `slideInLeft`   – starts to the left, animates **right** into place.

### Slide Out (set **ending** position)
- `slideOutLeft`   – ends off-screen to the left.
- `slideOutRight`  – ends off-screen to the right.
- `slideOutTop`    – ends off-screen above.
- `slideOutBottom` – ends off-screen below.

> You can use one “in” and one “out” on the same element (e.g., `slideInLeft slideOutRight`) to define a custom path. If no “out” class is present, the element ends at its original location.

### Fade
- `fadeIn`  – starts with `opacity: 0` and fades to visible.
- `fadeOut` – ends with `opacity: 0` (element will be `visibility:hidden` for a11y after animation).

---

## Data Attributes

Attach these to the element to control behavior:

| Attribute | Example | Purpose |
|---|---|---|
| `data-animationPane` | `data-animationPane="#animationPane"` | Container to measure from (defaults to `#courseWindow`). |
| `data-chain` | `data-chain="mybox"` | **Next element id** to animate after this one finishes (omit `#`). |
| `data-beginSound` | `data-beginSound="waitAMinute"` | Sound id/name to play at animation start (`course.playSound(name)`). |
| `data-endSound` | `data-endSound="wow"` | Sound id/name to play at animation end. |
| `data-startFunction` | `data-startFunction="MyHooks.onStart"` | Global function to call at start. Receives the element DOM node. |
| `data-endFunction` | `data-endFunction="MyHooks.onEnd"` | Global function to call at end. Receives the element DOM node. |
| `data-duration` | `data-duration="0.8"` | Seconds; overrides default duration. |
| `data-delay` | `data-delay="0.2"` | Seconds; start delay. |
| `data-easing` | `data-easing="ease-in-out"` | CSS timing function (`ease`, `ease-in`, `cubic-bezier(...)`, etc.). |

> **Note:** `data-chain` expects just the id **without `#`** (e.g., `data-chain="mybox"`). The code calls `playAnimation('mybox')`.

---

## HTML Examples

### 1) Simple slide in from left + fade in
```html
<div id="animated"
     class="animateMe slideInLeft fadeIn"
     data-duration="0.8"
     data-delay="0.2"
     data-easing="ease-out">
  ANIMATION
</div>
```

### 2) Slide in from top, then slide out to right, with sounds and callbacks, chained
```html
<div id="headline"
     class="animateMe slideInTop slideOutRight"
     data-animationPane="#animationPane"
     data-beginSound="waitAMinute"
     data-endSound="wow"
     data-startFunction="MyHooks.onHeadlineStart"
     data-endFunction="MyHooks.onHeadlineEnd"
     data-chain="cta"
     data-duration="1.0"
     data-easing="ease-in-out">
  Headline
</div>

<div id="cta"
     class="animateMe slideInBottom fadeIn"
     data-duration="0.6">
  Call To Action
</div>

<script>
  window.MyHooks = {
    onHeadlineStart(el){ console.log('start', el.id); },
    onHeadlineEnd(el){   console.log('end',   el.id); }
  };
</script>
```

### 3) Custom pane
```html
<div id="animationPane">
  <div id="box"
       class="animateMe slideInRight"
       data-animationPane="#animationPane">
    Pane-relative animation
  </div>
</div>
```

---

## Typical Flow

1. **Inject** your page HTML into the DOM (e.g., `#currentPage`).
2. **Call** `animation.setUpAnimation()` to:
   - compute container-relative start/target offsets,
   - set starting `transform/opacity`,
   - write a `data-animation` JSON blob the engine uses to animate.
3. **Call** `animation.playAnimation('elementId')` for each element you want to run first.
   - Elements can **chain** to the next using `data-chain`.

> The engine respects **prefers-reduced-motion**: when enabled, it jumps to the end state and still fires callbacks/sounds/chain.

---

## Accessibility Notes

- While animating **in** (opacity → visible), the code ensures the element is visible and focusable (`aria-hidden` removed, `tabindex` restored).
- If an element ends with `opacity: 0` (e.g., `fadeOut`), it’s set to `visibility:hidden` and `aria-hidden` with focusability suppressed.
- Avoid animating large blocks of interactive controls at once; stagger important items or provide a “Skip Animations” control if needed.

---

## Troubleshooting

- **Nothing moves:** Ensure the element has `class="animateMe"` and you called `setUpAnimation()` **before** `playAnimation(...)`.
- **Element starts in the wrong place:** Confirm the container id in `data-animationPane` is correct and that container has stable layout (no transforms that change geometry unless intended).
- **Chaining doesn’t run:** Check that `data-chain` contains only the **id** (e.g., `cta` not `#cta`), and that the chained element exists and has `animateMe`.
- **Callbacks don’t fire:** Make sure `window.MyHooks.onStart` / `onEnd` exist before `playAnimation` runs, and the names match your data attributes.

---

## Quick Starter Snippet

```html
<div id="courseWindow">
  <div id="animated" class="animateMe slideInLeft fadeIn"
       data-duration="0.8" data-delay="0.2" data-chain="animatedTwo">
    First
  </div>

  <div id="animatedTwo" class="animateMe slideInBottom">
    Second
  </div>
</div>

<script>
  const animation = new Animation(course, null);
  animation.init();
  animation.setUpAnimation();
  animation.playAnimation('animated');
</script>
```
