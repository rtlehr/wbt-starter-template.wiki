# Animation Class — Usage Guide

This guide explains how to use the `Animation` class to animate elements in your Web‑Based Training (WBT) templates using jQuery + CSS transitions, with accessible defaults and optional **typewriter** and **zoom** effects.

> **Quick start**
> 1. Instantiate the class and call `setUpAnimation()` after your DOM/content is in place.
> 2. Add `.animateMe` to any element you want animated and optionally add one or more animation classes, e.g. `.slideInLeft`, `.fadeIn`, `.zoomIn`, `.typewriter`.
> 3. Trigger an animation with `playAnimation(selectorOrElement)` — can be chained via `data-chain`.

---

## Table of Contents
- [Initialization](#initialization)
- [Core Concepts](#core-concepts)
- [Supported Animation Behaviors](#supported-animation-behaviors)
  - [Slide In / Slide / Slide Out](#slide-in--slide--slide-out)
  - [Fade In / Fade Out](#fade-in--fade-out)
  - [Zoom (scale) with Anchors](#zoom-scale-with-anchors)
  - [Typewriter](#typewriter)
- [Data Attributes Reference](#data-attributes-reference)
- [Examples](#examples)
  - [Simple Fade In](#simple-fade-in)
  - [Slide In From Left then Chain Another](#slide-in-from-left-then-chain-another)
  - [Zoom In from Bottom-Right](#zoom-in-from-bottom-right)
  - [Zoom Out anchored at Top-Center](#zoom-out-anchored-at-top-center)
  - [Typewriter with Speed](#typewriter-with-speed)
  - [Combined: Slide + Fade + Zoom + Chain](#combined-slide--fade--zoom--chain)
- [Accessibility Behavior](#accessibility-behavior)
- [API](#api)
- [Tips](#tips)
- [Troubleshooting](#troubleshooting)

---

## Initialization

```html
<!-- Typical container -->
<div id="courseWindow">
  <!-- animated items will go inside here -->
</div>
```

```js
// Assume `mqPhone` is a MediaQueryList that matches the phone breakpoint
const course = window.course; // your app object that provides playSound(), etc.
const pageInfo = {};          // optional meta if you use it
const anim = new Animation(course, pageInfo);

// After your page content is rendered:
anim.setUpAnimation();

// Later (e.g., on page enter or button click):
anim.playAnimation('.myIntroBlock'); // any selector or element
```

> **Note:** On phones (`mqPhone.matches === true`) the class exits early to avoid motion.

---

## Core Concepts

- **Prepare** elements with `.animateMe` and optional animation classes (e.g., `.slideInLeft`, `.fadeIn`, `.zoomIn`, `.typewriter`).  
- **Configure** with `data-*` attributes for timing (`data-duration`, `data-delay`), motion, chaining, sounds, and zoom/anchor settings.  
- **Run** animations programmatically via `playAnimation(target)`; chaining is supported with `data-chain`.

The class computes relative movement **inside an animation pane** (default `#courseWindow`), using element and container geometry.

---

## Supported Animation Behaviors

### Slide In / Slide / Slide Out

**Slide In** (element starts out of view and moves in):
- `.slideInLeft`
- `.slideInRight`
- `.slideInTop`
- `.slideInBottom`

**Slide** (element moves within the pane):
- `.slideLeft`
- `.slideRight`
- `.slideTop`
- `.slideBottom`

**Slide Out** (element exits the pane):
- `.slideOutLeft`
- `.slideOutRight`
- `.slideOutTop`
- `.slideOutBottom`

### Fade In / Fade Out
- `.fadeIn` (initial opacity set to 0; will animate to visible)
- `.fadeOut` (animates to opacity 0 and hides/focus-blocks at end)

### Zoom (scale) with Anchors

- Use `.zoomIn` or `.zoomOut` **or** set `data-zoom` directly (either works).  
- Set `data-zoom="<number>"` where `2` is 200%, `0.5` is 50%, etc.  
- Control the **anchor** (i.e., `transform-origin`) using either:
  - Per-axis: `data-horizontalAnchor="left|center|right"` and  
    `data-verticleAnchor="top|center|bottom"` *(supports both `verticle` and `vertical` spellings)*
  - **Legacy combined:** `data-anchor="left-top|right-top|left-bottom|right-bottom|center"`

> The scale is composed with translate as: `scale(s) translate(x, y)` so that **translate distances are not scaled**.

### Typewriter

- Add `.typewriter` to run a progressive text reveal on the element’s text content.
- Optional `data-cps="<chars per second>"` to set the typing speed. If omitted, the typing uses the `data-duration` to infer speed.  
- During typing, the full text is preserved in `aria-label` and the visible portion is updated inside an internal `<span class="tw-txt" aria-hidden="true">` for screen reader sanity.

---

## Data Attributes Reference

General timing:
- `data-duration="0.6"` — total animation duration (seconds). Default: `1` in setup, or `0.6` in play fallback.
- `data-delay="0.2"` — delay before animation starts (seconds). Default: `0`.

Sounds:
- `data-beginSound="idOrKey"` — played at animation start.
- `data-endSound="idOrKey"` — played at animation end.

Callbacks:
- `data-startFunction="globalFnName"` — called with the element at start.
- `data-endFunction="globalFnName"` — called with the element at end.

Chaining:
- `data-chain=".selectorOrId"` — runs `playAnimation()` on this target after the current animation ends.

Container / pane:
- `data-animationPane="#courseWindow"` — container selector used to compute movement bounds. Defaults to `#courseWindow`.

Opacity (implicit via classes):
- `.fadeIn` sets initial opacity `0` (will animate to visible).
- `.fadeOut` animates to `0`.

Slide directions (implicit via classes):
- `.slideInLeft|Right|Top|Bottom`
- `.slideLeft|Right|Top|Bottom`
- `.slideOutLeft|Right|Top|Bottom`

Typewriter:
- `.typewriter` — enables typing effect.
- `data-cps="25"` — characters per second (optional; overrides duration-based timing).

Zoom (scale):
- `.zoomIn` / `.zoomOut` — mark the element as using zoom behavior (optional if you set `data-zoom`).
- `data-zoom="2"` — target scale (2 = 200%). If omitted but `.zoomIn/.zoomOut` is present, scale defaults to `1` (no-op) unless you provide it.
- **Anchor — per-axis (preferred)**
  - `data-horizontalAnchor="left|center|right"`
  - `data-verticleAnchor="top|center|bottom"` *(also accepts `data-verticalAnchor`)*
- **Anchor — legacy single value (optional)**
  - `data-anchor="left-top|right-top|left-bottom|right-bottom|center"`

> If both per-axis and legacy are present, **per-axis wins**. If none are present, anchor defaults to `center` (`50% 50%`).

---

## Examples

### Simple Fade In

```html
<div class="animateMe myIntroBlock fadeIn"
     data-duration="0.6"
     data-delay="0.1">
  Welcome to the course!
</div>

<script>
anim.setUpAnimation();
anim.playAnimation('.myIntroBlock');
</script>
```

### Slide In From Left then Chain Another

```html
<div id="firstBlock"
     class="animateMe slideInLeft fadeIn"
     data-duration="0.8"
     data-delay="0.1"
     data-chain="#secondBlock">
  First content
</div>

<div id="secondBlock"
     class="animateMe slideInBottom"
     data-duration="0.7">
  Second content
</div>

<script>
anim.setUpAnimation();
anim.playAnimation('#firstBlock'); // #secondBlock will auto-play after
</script>
```

### Zoom In from Bottom-Right

```html
<div id="photo"
     class="animateMe zoomIn fadeIn"
     data-zoom="1.6"
     data-horizontalAnchor="right"
     data-verticleAnchor="bottom"
     data-duration="0.9"
     data-delay="0.15">
  <img src="hero.jpg" alt="Resort beach view">
</div>

<script>
anim.setUpAnimation();
anim.playAnimation('#photo');
</script>
```

### Zoom Out anchored at Top-Center

```html
<div id="logo"
     class="animateMe zoomOut"
     data-zoom="0.5"
     data-horizontalAnchor="center"
     data-verticalAnchor="top"
     data-duration="0.6">
  <img src="logo.svg" alt="Brand logo">
</div>

<script>
anim.setUpAnimation();
anim.playAnimation('#logo');
</script>
```

### Typewriter with Speed

```html
<h2 id="title"
    class="animateMe typewriter fadeIn"
    data-cps="24"          <!-- 24 characters per second -->
    data-duration="2"      <!-- also used for fade timing -->
    data-delay="0.2">
  Welcome to Orientation
</h2>

<script>
anim.setUpAnimation();
anim.playAnimation('#title');
</script>
```

### Combined: Slide + Fade + Zoom + Chain

```html
<div id="pic"
     class="animateMe slideInRight zoomIn fadeIn"
     data-zoom="1.3"
     data-horizontalAnchor="left"
     data-verticleAnchor="center"
     data-duration="1.0"
     data-delay="0.1"
     data-chain="#caption">
  <img src="team.jpg" alt="Team photo">
</div>

<div id="caption"
     class="animateMe typewriter"
     data-duration="2"  <!-- used to compute typing speed if data-cps not given -->
     data-delay="0.0">
  Meet the resort staff you’ll work with every day.
</div>

<script>
anim.setUpAnimation();
anim.playAnimation('#pic'); // then #caption types in
</script>
```

---

## Accessibility Behavior

- When an element is hidden (e.g., ends with `.fadeOut` or opacity 0), it receives `aria-hidden="true"` and **all focusable descendants get `tabindex="-1"`** to keep keyboard users out of offscreen content. Previous `tabindex` values are remembered and restored when the element becomes visible again.
- **Typewriter** uses `aria-label` to expose the full text to assistive tech while visually revealing characters.
- **Reduced motion**: If the user prefers reduced motion (`prefers-reduced-motion: reduce`), animations skip transitions; typewriter instantly reveals full text, and callbacks still fire.

---

## API

### `setUpAnimation()`
Pre-computes initial offsets and target values, sets `data-animation` JSON for each `.animateMe` element, and ensures visibility. Also prepares typewriter nodes and sets `transform-origin` for zoom based on the anchor data.

### `playAnimation(target)`
Runs the animation for the given element (selector string or jQuery element). Applies CSS transitions for `transform` and `opacity`, runs start/end callbacks, plays sounds, and supports chaining via `data-chain`.

### `parseAnimationJSON($el)`
Internal: Normalizes and parses the `data-animation` JSON payload produced during setup.

---

## Tips

- **Order of transforms matters**: The class applies `scale(...) translate(...)` so that translate distances aren’t scaled by zoom.
- Use `data-animationPane` if your element’s motion should be computed relative to a different container than `#courseWindow`.
- For sequences, prefer **chaining** multiple small animations over one long one for better responsiveness.
- You can implement custom easing by adding `data-easing="ease|ease-in|cubic-bezier(...)"` and reading it in your fork (the class currently defaults to `linear`, but you can extend it similarly to duration/delay).

---

## Troubleshooting

- **Nothing happens on mobile**: The class bails out when `mqPhone.matches === true`. Confirm your media query or run on a non-phone breakpoint.
- **Transition didn’t fire**: A safety timer triggers `transitionend` as a guard; ensure you’re not repeatedly toggling styles mid‑animation.
- **Zoom origin feels off**: Verify your anchor attributes. Per-axis wins:
  - `data-horizontalAnchor="left|center|right"`
  - `data-verticleAnchor="top|center|bottom"` (or `data-verticalAnchor`)
- **Text jumps with typewriter**: Avoid nested inline tags inside the typing node; the class replaces the element’s text with a single span.

---

## License / Attribution

This documentation describes the `Animation` class as provided in your WBT project, extended with **zoom** and **per‑axis anchor** support (`data-horizontalAnchor`, `data-verticleAnchor`/`data-verticalAnchor`). Adjust and reuse within your codebase as needed.
