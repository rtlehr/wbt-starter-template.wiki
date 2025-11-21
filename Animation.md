# Animation Class Usage Guide

## Overview

The **Animation** class is a lightweight, GSAP-powered animation engine designed for novice and intermediate developers.  
It lets you animate HTML elements using simple JSON-based instructions directly inside the HTML.

Animations can:
- Slide elements in/out
- Move elements partially
- Fade in/out
- Scale elements
- Move ("goto") an element to another element's position
- Chain multiple animations together
- Call custom JavaScript functions on start/end
- Trigger animations from buttons without writing JS

---

## Getting Started

### 1. Include Required Libraries

```html
<script src="https://code.jquery.com/jquery-3.7.1.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/gsap.min.js"></script>

<!-- Your Animation.js file -->
<script src="Animation.js"></script>
```

---

## Basic Setup

### 2. Create an Animation Pane

```html
<div id="animParent" style="position:relative; width:800px; height:500px; padding:25px;">
```

---

## Adding an Animated Element

### 3. HTML Example

```html
<div id="box"
     class="animateMe"
     data-animationpane="#animParent"
     data-transformorigin="center"
     data-playbutton="#playBtn"
     data-animation='[
       { "type": "slideInRight" },
       { "type": "fadeOut" }
     ]'>
  Animate me
</div>
```

---

# JSON Animation Step Reference

Each animation step inside **data-animation** is a JSON object.

Example:

```json
[
  { "type": "slideRight", "duration": 1 },
  { "type": "fadeOut", "delay": 0.5 }
]
```

### Supported Fields

| Field | Description |
|-------|-------------|
| **type** | The animation type (required) |
| **duration** | How long the animation lasts (default: 1) |
| **delay** | Time before animation starts |
| **ease** | GSAP easing string (`"power2.out"` etc.) |
| **moveFactor** | 0–1 value controlling sliding distance |
| **sFunction** | JS function to call at start |
| **eFunction** | JS function to call at end |
| **chain** | Selector of another element to animate afterward |
| **gotoTarget** | Selector used only with `"goto"` |

---

# Animation Types

### Slide Animations

| Type | Description |
|------|-------------|
| slideInRight | Starts off-screen left → moves to original position |
| slideInLeft | Starts off-screen right → moves to original position |
| slideInUp | Starts below → moves into position |
| slideInDown | Starts above → moves into position |
| slideOutRight | Moves fully outside the right of the pane |
| slideOutLeft | Moves fully outside to the left |
| slideOutUp | Moves out the top |
| slideOutDown | Moves out the bottom |
| slideRight | Moves partially toward right |
| slideLeft | Moves partially toward left |
| slideUp | Moves partially upward |
| slideDown | Moves partially downward |

---

### Fade Animations
```json
{ "type": "fadeIn" }
{ "type": "fadeOut" }
```

### Scale Animation
```json
{ "type": "scale", "sAmount": 1.5 }
```

---

### GOTO Animation (NEW)

Moves an animated element to another element’s position:

```json
{
  "type": "goto",
  "gotoTarget": "#targetElement"
}
```

---

## Auto‑Trigger Animation from a Button

Add:

```html
data-playbutton="#buttonId"
```

Example:

```html
<button id="playBtn">Play</button>

<div class="animateMe"
     data-playbutton="#playBtn"
     data-animation='[
       {"type":"slideRight"},
       {"type":"fadeOut"}
     ]'></div>
```

---

## JavaScript Initialization

```html
<script>
$(function () {
    const animation = new Animation();
    animation.initAnimations();
});
</script>
```

---

## Full Working Example

```html
<div id="animParent" style="position:relative; width:800px; height:500px; padding:25px;">

  <div id="gotoTarget" style="position:absolute; top:350px; left:575px; width:25px; height:25px; background:aqua;"></div>

  <div id="box"
       class="animateMe"
       data-animationpane="#animParent"
       data-transformorigin="bottom-right"
       data-playbutton="#playBtn"
       data-animation='[
         { "type": "goto", "gotoTarget": "#gotoTarget" },
         { "type": "slideRight" }
       ]'>
    Animate me
  </div>

</div>

<button id="playBtn">Play Animation</button>
```

---

## Notes

- Avoid mixing CSS `top/left` with GSAP transforms.
- Use `"scale"` carefully—scaled elements still calculate padded/margined boundaries correctly.
- You can chain animations infinitely.

---

## File Information

This file: **Animation-Usage-Guide.md**

