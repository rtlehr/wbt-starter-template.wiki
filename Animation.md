# Animation Class – Usage Guide

This document explains how to use the **Animation** class included in the WBT framework.  
It is designed to provide easy-to-use animations for UI elements using **GSAP** and **jQuery**, while staying readable and friendly for novice developers.

---

# 📌 Overview

The Animation class allows you to:

- Animate any element by adding the class `animateMe`
- Define animations entirely using HTML attributes  
- Create multi-step animations using JSON  
- Trigger functions when animations start or end  
- Chain animations together  
- Reset an element to its original location  
- Control easing, duration, transform origins, and more

This system works inside a *pane* (container), allowing animations to move in relation to a specific bounding box — not the entire page.

---

# 📦 Requirements

Your project must include:

```html
<script src="https://code.jquery.com/jquery-3.7.1.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/gsap.min.js"></script>
<script src="core/js/core.js"></script>
```

# Animation JSON Reference

Each animatable element uses the `data-animation` attribute to define **one or more animation steps**.

```html
<div class="animateMe"
     data-animationpane="#animParent"
     data-transformorigin="center"
     data-animation='[
       { "type": "slideDown fadeIn", "duration": 1 },
       { "type": "slideRight", "duration": 1.2 },
       { "type": "slideUp", "duration": 0.8 },
       { "type": "slideLeft", "duration": 0.8 }
     ]'>
  Animate me
</div>
```

- `data-animation` is a **JSON array**.  
- Each **object** in the array is **one animation step**.  
- Every time `playAnimation()` is called, the **next step** is used.  
  When it reaches the last step, it loops back to the first.

---

## Step Object Structure

Each step is a JSON object:

```json
{
  "type": "slideDown fadeIn scale",
  "duration": 1,
  "delay": 0.2,
  "ease": "power2.out",
  "moveFactor": 0.5,
  "sAmount": 1.5,
  "sFunction": "myStartFunction",
  "eFunction": "myEndFunction",
  "chain": "#otherElement"
}
```

### Required

| Field | Type   | Description |
|-------|--------|-------------|
| `type` | string | What the animation does. Can contain one or more keywords like `"slideDown fadeIn"` |

### Optional

| Field       | Type    | Default       | Description |
|-------------|---------|---------------|-------------|
| `duration`  | number  | `1`           | Time in seconds for this step |
| `delay`     | number  | `0`           | Time in seconds to wait before starting this step |
| `ease`      | string  | `"power1.out"` | GSAP easing function name |
| `moveFactor`| number  | `1`           | How far to move toward the target (1 = full, 0.5 = half) |
| `sAmount`   | number  | `1`           | New scale amount when `type` includes `"scale"` |
| `sFunction` | string  | `null`        | Name of a global function to call when the animation starts |
| `eFunction` | string  | `null`        | Name of a global function to call when the animation ends |
| `chain`     | string  | `null`        | Selector of another element to animate when this step finishes |

---

## Supported `type` Keywords

You can combine type keywords in one string, e.g. `"slideDown fadeIn"` or `"slideOutRight scale"`.

### Slide In
Move from outside the pane **back to home**:

- `slideInLeft`
- `slideInRight`
- `slideInUp`
- `slideInDown`

### Slide Out
Move **outside** the pane completely:

- `slideOutLeft`
- `slideOutRight`
- `slideOutUp`
- `slideOutDown`

### Slide (Partial)
Partial movement **inside** the pane using `moveFactor`:

- `slideLeft`
- `slideRight`
- `slideUp`
- `slideDown`

### Fade
- `fadeIn`
- `fadeOut`

### Scale  
- `scale` (uses `sAmount`)

---

## Easing Options

Common GSAP ease values:

- `power1.out` (default)
- `power2.out`
- `power3.inOut`
- `sine.out`
- `back.out`
- `bounce.out`
- `elastic.out`

---

## Start & End Functions

```json
{
  "type": "slideRight fadeIn",
  "sFunction": "onIntroStart",
  "eFunction": "onIntroEnd"
}
```

Functions must exist on `window`:

```js
function onIntroStart() { console.log("Intro start"); }
function onIntroEnd()   { console.log("Intro end"); }
```

---

## Chaining

```json
{
  "type": "slideOutLeft",
  "chain": "#nextBox"
}
```

When step finishes:

```js
animation.playAnimation("#nextBox");
```

---

## Element Attributes

### **data-animationpane**
Defines the boundaries for slides:

```html
<div data-animationpane="#animParent">
```

### **data-transformorigin**
Controls how scaling shifts movement.

Supported values:

- top-left, top-center, top-right  
- center-left, center, center-right  
- bottom-left, bottom-center, bottom-right  

Example:

```html
<div data-transformorigin="bottom-right">
```

---
## 🔘 Button Triggers with `data-playbutton`

To make an element play its animation when a button is clicked — **without writing custom JavaScript** — you can use the `data-playbutton` attribute.

### How it works

On any `.animateMe` element, add:

- `data-playbutton="#buttonId"`

When `Animation.initAnimations()` runs, it will:

1. Look for `data-playbutton` on each `.animateMe`.
2. Attach a click handler to that button.
3. When the button is clicked, it calls `playAnimation()` for that element.

You do **not** need to write your own jQuery for basic click-to-animate behavior.

### Example

```html
<div id="animParent" style="position: relative; height: 400px; width: 600px; border: 1px solid #ccc;">

  <div id="box"
       class="animateMe"
       data-animationpane="#animParent"
       data-transformorigin="center"
       data-playbutton="#playBox"
       data-animation='[
         { "type": "slideInRight fadeIn", "duration": 1 },
         { "type": "slideDown",          "duration": 1 },
         { "type": "slideLeft",          "duration": 1 },
         { "type": "slideUp",            "duration": 1 }
       ]'>
    Animate me
  </div>

</div>

<button id="playBox">Play Box Animation</button>

---

This reference explains everything needed to configure animations using the `Animation` class.
