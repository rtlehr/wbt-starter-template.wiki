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

---

# 🧩 How Animations Work

Each animatable element contains:

1. The class **`animateMe`**
2. A reference to the container using **`data-animationpane`**
3. A transform anchor using **`data-transformorigin`**
4. A JSON animation list using **`data-animation`**

Each item in the `data-animation` JSON array is **one animation step**.

Example:

```json
[
  { "type": "slideDown", "duration": 1 },
  { "type": "slideRight", "duration": 1 },
  { "type": "slideUp", "duration": 1 },
  { "type": "slideLeft", "duration": 1 }
]
```

Every time `playAnimation()` is called, the system plays the *next* step and automatically loops back to the beginning.

---

# ⚙️ Available Animation Types

Common animation keywords:

| Movement | Description |
|---------|-------------|
| `slideInLeft`, `slideInRight` | Slide into the pane |
| `slideOutLeft`, `slideOutRight` | Slide out of the pane |
| `slideLeft`, `slideRight` | Move left/right relative to current position |
| `slideUp`, `slideDown` | Move up/down relative to current position |
| `fadeIn`, `fadeOut` | Adjust opacity |
| `scale` | Change size |

Optional properties within each step:

| Property | Purpose |
|----------|---------|
| `duration` | Time in seconds |
| `delay` | Delay before animation starts |
| `ease` | GSAP easing (e.g., `"power2.out"`) |
| `sFunction` | Function to call when animation starts |
| `eFunction` | Function to call when animation ends |
| `chain` | Element selector to animate immediately afterward |
| `moveFactor` | Percentage of movement (1 = full, 0.5 = half) |

---

# 🚀 Basic Usage Example

Below is a complete HTML example showing how to:

- Create an animation box
- Define multi-step animations
- Initialize the system
- Trigger animations on button click

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <title>GSAP Animation Class Demo</title>

  <!-- jQuery -->
  <script src="https://code.jquery.com/jquery-3.7.1.min.js"></script>

  <!-- GSAP -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/gsap.min.js"></script>

  <!-- Animation Class -->
  <script src="core/js/core.js"></script>

  <style>
    #box {
      width: 120px;
      height: 80px;
      background: #3498db;
      color: #fff;
      border-radius: 8px;
      display: flex;
      justify-content: center;
      align-items: center;
      position: relative;
    }
    #animParent {
      position: relative;
      height: 400px;
      width: 600px;
      border: 1px solid #aaa;
      margin-bottom: 20px;
    }
  </style>
</head>

<body>

<h1>Animation Class Demo</h1>

<div id="animParent">
  <div id="box"
       class="animateMe"
       data-animationpane="#animParent"
       data-transformorigin="center"
       data-animation='[
         { "type": "slideDown", "sFunction": "pageStartFunction", "eFunction": "pageEndFunction" },
         { "type": "slideRight" },
         { "type": "slideUp" },
         { "type": "slideLeft" }
       ]'>
    Animate me
  </div>
</div>

<button id="playBtn">Play Animation</button>

<script>
  // Initialize animation system
  $(function () {

    const animation = new Animation(null, null);

    // Prepare all .animateMe elements
    animation.initAnimations();

    $("#playBtn").on("click", function () {
      animation.playAnimation("#box");
    });
  });

  function pageStartFunction() {
    console.log("Start function called");
  }

  function pageEndFunction() {
    console.log("End function called");
  }
</script>

</body>
</html>
```

---

# 🔄 Resetting an Element

You can instantly reset any animated element to its original position:

```js
animation.resetToOrigin("#box");
```

This uses the position stored during `initAnimations()`.

---

# 🔗 Chaining Animations

To automatically trigger another animation when one finishes:

```json
{
  "type": "slideDown",
  "chain": "#otherElement"
}
```

---

# 🔉 Start & End Callbacks

You can run JavaScript functions when animations begin or end:

```json
{
  "type": "slideRight",
  "sFunction": "myStartFunction",
  "eFunction": "myEndFunction"
}
```

---

# 🎚️ Easing Options

Useful GSAP easing values:

- `"power1.out"`
- `"power2.out"`
- `"power3.inOut"`
- `"sine.out"`
- `"back.out"`
- `"bounce.out"`
- `"elastic.out"`

---

# 🎯 Move Factor (Partial Movement)

To move only part of the total distance:

```json
{ "type": "slideRight", "moveFactor": 0.5 }
```

---

# 📚 Summary

The Animation class provides a simple, flexible system for sliding, fading, scaling, and sequencing UI animations.  
All animation behavior is defined through easy‑to‑read HTML attributes and JSON, making it ideal for both novice and experienced developers.
