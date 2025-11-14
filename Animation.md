# Animation Class Usage Guide

This document explains how to use the custom `Animation` class for your WBT pages.

---

## 1. Overview

The `Animation` class lets you:
- Animate any element with the `.animateMe` class.
- Define **one or more animation steps** using a JSON array in `data-animation`.
- Chain animations from one element to another.
- Combine styles like slide, fade, zoom, and typewriter effects.
- Respect user `prefers-reduced-motion` accessibility settings.
- Keep per-element animation progress (no index mixing).

You typically do **three things**:
1. Include the `Animation` class in your project and create a `course.animation` instance.
2. Call `setUpAnimation()` **after the page is loaded**.
3. Use `course.playAnimation(...)` to run animations.

---

## 2. Basic Setup

### 2.1 HTML Structure

Add `.animateMe` to any element you want to animate. Example:

```html
<div class="row">
  <div class="col-md-6" id="animationPane" style="overflow: hidden;">
    <div id="animated"
         class="animateMe"
         data-animation='[
           { "style": "slideInRight fadeIn", "duration": 1, "delay": 0, "chain": "#animatedTwo" },
           { "style": "slideOutLeft fadeOut", "duration": 1, "delay": 0 }
         ]'
         data-animationPane="#animationPane"
         style="background-color: aqua;">
      ANIMATION
    </div>
  </div>

  <div class="col-md-6">
    <div id="animatedTwo"
         class="animateMe"
         data-animation='[
           { "style": "slideInLeft fadeIn", "duration": 1, "delay": 0 }
         ]'
         style="background-color: yellowgreen;">
      ANIMATION Two
    </div>
  </div>
</div>
```

### 2.2 JS Initialization

Somewhere in your course bootstrap code (after jQuery and the `Animation` class are loaded):

```js
// Example: in your Course constructor or after page load
course.animation = new Animation(course, {});

// After page HTML is inserted and ready:
course.animation.setUpAnimation();
```

You can then play animations using:

```js
course.animation.playAnimation("#animated");
```

If you expose a wrapper on `course` (e.g., `course.playAnimation = (...args) => course.animation.playAnimation(...args);`),
you can keep using:

```js
course.playAnimation("#animated");
```

---

## 3. Data Attributes and JSON Format

### 3.1 `data-animation`

Each `.animateMe` element uses `data-animation` to define **one or more steps**.

- A single step can be an object.
- Multiple steps are an array of objects.
- Each step can contain:

| Property        | Type      | Required | Description                                                                                   |
|-----------------|-----------|----------|-----------------------------------------------------------------------------------------------|
| `style`         | string    | ✔        | Space-separated list of styles (e.g., `"slideInRight fadeIn"`).                              |
| `duration`      | number    | ✖        | Duration in seconds. Defaults to `1` if not set.                                             |
| `delay`         | number    | ✖        | Delay before starting, in seconds. Defaults to `0`.                                          |
| `startFunction` | string    | ✖        | Name of global JS function to call at animation start.                                       |
| `endFunction`   | string    | ✖        | Name of global JS function to call at animation end.                                         |
| `chain`         | string    | ✖        | Selector (`#id` or `.class`) for the **next element** to animate after this step finishes.   |
| `beginSound`    | string    | ✖        | Sound id passed to `course.playSound()` at start.                                            |
| `endSound`      | string    | ✖        | Sound id passed to `course.playSound()` at end.                                              |
| `scale`         | number    | ✖        | Zoom scale factor (used with `"zoom"` style).                                                |
| `left`          | number    | ✖        | Final translate **X** in pixels. Usually auto-calculated from the style.                     |
| `top`           | number    | ✖        | Final translate **Y** in pixels. Usually auto-calculated from the style.                     |
| `opacity`       | number    | ✖        | Final opacity (0–1). Auto-set by `fadeIn` / `fadeOut` if not provided.                       |

#### Example: Multiple Steps

```html
<div id="box" class="animateMe"
     data-animation='[
       { "style": "slideInLeft fadeIn",  "duration": 1, "delay": 0               },
       { "style": "slideOutBottom",      "duration": 0.8, "delay": 0.2           }
     ]'>
  Hello
</div>
```

### 3.2 `data-animationPane`

`data-animationPane` defines the container whose width/height are used to compute slide distances.

```html
<div id="pane" style="overflow:hidden;">
  <div id="box"
       class="animateMe"
       data-animation='[{"style":"slideInRight"}]'
       data-animationPane="#pane">
    Slide in within this pane
  </div>
</div>
```

If not provided, it defaults to `#courseWindow`.

---

## 4. Supported Styles and Directions

All styles are **case-insensitive** and can be combined in `style` with spaces.

### 4.1 Slide In

- `"slideInLeft"` – slides in from the **left**, moving right.
- `"slideInRight"` – slides in from the **right**, moving left.
- `"slideInTop"` – slides in from the **top**, moving down.
- `"slideInBottom"` – slides in from the **bottom**, moving up.

The element ends at its natural position inside the pane.

### 4.2 Slide Out (from Current Position)

These use the element’s **current transform** and move straight off-screen:

- `"slideOutLeft"` – moves left and off the pane horizontally.
- `"slideOutRight"` – moves right and off the pane horizontally.
- `"slideOutTop"` – moves up and off the pane vertically.
- `"slideOutBottom"` – moves down and off the pane vertically.

These never move diagonally unless you combine them with conflicting custom `left`/`top`.  
They **preserve the orthogonal axis** (e.g., slideOutTop keeps the current X, only changes Y).

### 4.3 Fade

- `"fadeIn"` – sets initial opacity to 0, and animates to 1 (unless overridden).
- `"fadeOut"` – animates opacity to 0.

You can use them alone or combined with any slide style:

```json
{ "style": "slideInRight fadeIn", "duration": 1 }
{ "style": "slideOutBottom fadeOut", "duration": 0.8 }
```

### 4.4 Typewriter

- `"typewriter"` – reveals text one character at a time.

Usage:

```html
<div id="tw" class="animateMe"
     data-animation='[
       { "style": "typewriter fadeIn", "duration": 2 }
     ]'>
  This text will type itself.
</div>
```

The class automatically:
- Saves the full text in `data-tw-full`.
- Creates a `<span class="tw-txt">` to display the typing.
- Respects reduced-motion (shows full text instantly).

You can override typing speed with `data-cps` (characters per second):

```html
<div id="tw2" class="animateMe"
     data-cps="30"
     data-animation='[{"style":"typewriter"}]'>
  Faster typing...
</div>
```

### 4.5 Zoom

To zoom, you can:

- Include `"zoom"` in `style` and use `scale`:
- Or add a `.zoom` class/`data-zoom` on the element.

```html
<div id="zoomBox" class="animateMe zoom"
     data-animation='[
       { "style": "slideInBottom zoom fadeIn", "scale": 1.2, "duration": 1 }
     ]'>
  Zoom-in slide
</div>
```

You can also set `data-horizontalAnchor` and `data-verticleAnchor` (or `data-verticalAnchor`) to control `transform-origin`:

- `data-horizontalAnchor="left|center|right"`
- `data-verticleAnchor="top|center|bottom"`

Example:

```html
<div id="zoomFromBottomCenter"
     class="animateMe zoom"
     data-horizontalAnchor="center"
     data-verticleAnchor="bottom"
     data-animation='[{"style":"zoom fadeIn", "scale":1.5}]'>
  Anchored zoom
</div>
```

---

## 5. Playing Animations

### 5.1 Basic Call

```js
course.playAnimation("#animated");
```

- Looks up the element.
- Uses its **current step index** (stored per element).
- Plays that step.
- Automatically advances the index for the next call.

### 5.2 Explicit Step Index

You can jump to a specific step index (0-based):

```js
// Play step 0
course.playAnimation("#animated", 0);

// Play step 1
course.playAnimation("#animated", 1);
```

The internal index is clamped to the range `0 ... (steps - 1)`.

### 5.3 Per-Element Index Tracking

Each element keeps its own index:

- Stored as `data('_animIndex')` (jQuery data).
- Also mirrored as `data-currentIndex` (HTML attribute) for debugging.

So multiple elements can be animated independently without indices getting mixed up.

---

## 6. Chaining Animations

Use `chain` in a step to trigger another element when that step finishes:

```html
<div id="box1" class="animateMe"
     data-animation='[
       { "style": "slideInLeft fadeIn", "duration":1, "chain":"#box2" },
       { "style": "slideOutRight fadeOut", "duration":0.8 }
     ]'>
  First
</div>

<div id="box2" class="animateMe"
     data-animation='[
       { "style": "slideInRight fadeIn", "duration":1 }
     ]'>
  Second
</div>
```

When `box1` step 0 ends, `playAnimation("#box2")` is automatically called.

You can still manually call `course.playAnimation("#box1")` again later to run the next step.

---

## 7. Start/End Functions and Sounds

### 7.1 Start / End Functions

Each step can call **global functions** on start/end:

```html
<div id="animated"
     class="animateMe"
     data-animation='[
       {
         "style": "slideInBottom fadeIn",
         "duration": 1,
         "startFunction": "onInStart",
         "endFunction": "onInEnd"
       }
     ]'>
  ...
</div>
```

In JS:

```js
function onInStart(el) {
  console.log("Animation started on:", el.id);
}

function onInEnd(el) {
  console.log("Animation ended on:", el.id);
  // Example: trigger next step
  course.playAnimation("#animated");
}
```

- Functions must be reachable on `window` (global scope).
- The element DOM node is passed as the first argument.

### 7.2 Sounds

If your `course` object supports `playSound(id)` and `stopSound(id)`,
you can specify `beginSound` and `endSound` per step:

```html
<div id="withSound"
     class="animateMe"
     data-animation='[
       {
         "style": "slideInRight fadeIn",
         "duration": 1,
         "beginSound": "whooshIn",
         "endSound": "ding"
       }
     ]'>
  With sound
</div>
```

- `beginSound` is played at animation start.
- `endSound` is played at animation end.
- If reduced motion is on, sounds still play but the animation jumps to the end state.

---

## 8. Accessibility & Reduced Motion

- The class checks `prefers-reduced-motion: reduce` at construction.
- If enabled:
  - Animations skip transitions and jump to the final state.
  - Typewriter instantly shows the full text.
- Elements that become fully hidden (`opacity === 0`) are:
  - Marked `aria-hidden="true"` and removed from tab order.
- `_setHiddenForA11y` also preserves and restores original `tabindex` values.

This keeps the experience more accessible for users who prefer reduced motion or use screen readers.

---

## 9. Notes & Tips

1. Always call `setUpAnimation()` after the page’s DOM and layout are ready
   (after your page content is injected and visible).
2. Use `data-animationPane` to ensure slide distances are computed against the correct container.
3. Combine styles thoughtfully:
   - Common combos: `slideInRight fadeIn`, `slideOutBottom fadeOut`, `typewriter fadeIn`.
4. Use `data-currentIndex` in your browser dev tools to debug what step each element is on.
5. You can still use old class-based styles (e.g., `.slideInRight`) if you omit `style` in step 0,
   but **JSON `style` is preferred** going forward.

---

## 10. Minimal Working Example

```html
<div id="animationPane" style="overflow:hidden; position:relative;">
  <div id="animated"
       class="animateMe"
       data-animationPane="#animationPane"
       data-animation='[
         { "style": "slideInRight fadeIn", "duration": 1, "delay": 0 },
         { "style": "slideOutLeft fadeOut", "duration": 1, "delay": 0.5 }
       ]'
       style="position:absolute; background:#4caf50; color:#fff; padding:10px;">
    Hello Animation
  </div>
</div>

<script>
  // After page content is ready
  course.animation = new Animation(course, {});
  course.animation.setUpAnimation();

  // First step: slide in
  course.animation.playAnimation("#animated");

  // Later: play next step (slide out)
  // course.animation.playAnimation("#animated");
</script>
```

This should give you a clean reference for integrating and using the `Animation` class in your WBT templates.
