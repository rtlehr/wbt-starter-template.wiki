# InteractionCheck Class Documentation

The `InteractionCheck` class is a small utility that manages **page interactions** for your WBT (Web-Based Training) course. Its primary job is to:

- Track which required page elements have been **viewed / interacted with**.
- Control when the **Next** button is enabled or disabled.
- Optionally enforce a **specific order** in which interactions must be completed using `data-clickOrder`.
- Allow some interactions to be **non-click-based** (e.g., tooltips, modals closing, animations finishing) using the `.noClick` helper class.

This file describes how to use and integrate `InteractionCheck` in your project.

---

## Core Concepts

### Required Interactions

Any element on the page that must be completed before the learner can navigate away is marked with:

```html
class="notViewed"
```

When that requirement is satisfied, the element should be converted to:

```html
class="viewed"
```

The `InteractionCheck` class regularly inspects all `.notViewed` elements:

- If **any** `.notViewed` elements exist → the **Next** button is disabled.
- If **no** `.notViewed` elements remain → the **Next** button is enabled.

> You can still use other classes on the same element; `notViewed` and `viewed` simply signal completion state.

---

## Class Overview

```js
class InteractionCheck {

    constructor(course, int) {
        this.course = course;    // reference to the Course object (if you need it)
        this.interface = int;    // object responsible for turning Next on/off
    }

    // Main entry point – scans the page for .notViewed elements,
    // wires click handlers, and enforces click order (if used).
    checkForNotViewed() { ... }

    // Optional extension hook for other click logic (currently empty).
    addClickCheck() { ... }

    // Called to verify if all interactions are complete.
    // If no .notViewed elements remain, Next is enabled.
    checkInteractions() { ... }

    // Internal helper: figures out which ordered element should be "active" next.
    _updateClickOrderState() { ... }
}
```

You typically create one instance of this class per course/page context:

```js
const interactionCheck = new InteractionCheck(course, courseInterface);
interactionCheck.checkForNotViewed();
```

Where `courseInterface` is any object that implements:

```js
turnOffNextButton();
turnOnNextButton();
```

For example:

```js
const courseInterface = {
  turnOffNextButton() {
    $("#btnNext").prop("disabled", true);
  },
  turnOnNextButton() {
    $("#btnNext").prop("disabled", false);
  }
};
```

---

## HTML Markup Requirements

### 1. Basic Clickable Interaction

For a simple interaction where a user clicks something and then may proceed:

```html
<button class="notViewed">Click me before continuing</button>
```

- `InteractionCheck` will automatically attach a click handler.
- When the user clicks this element:
  - The element becomes `.viewed` instead of `.notViewed`.
  - The class reevaluates all other `.notViewed` elements.
  - If none remain, the Next button is enabled.

### 2. Ordered Interactions with `data-clickOrder`

If you want some interactions to be completed in a specific sequence, add `data-clickOrder`:

```html
<div class="notViewed" data-clickOrder="1">Step 1: Read this first</div>
<div class="notViewed" data-clickOrder="2">Step 2: Then click here</div>
<a href="https://example.com"
   class="notViewed"
   data-clickOrder="3"
   target="_blank">Step 3: Visit this link</a>
```

Behavior:

- Only the `.notViewed` element with the **lowest** `data-clickOrder` is considered **active**.
- Active element is marked with `.ic-active` and can be clicked to progress.
- Other ordered `.notViewed` elements receive `.ic-locked` and will **ignore clicks** until it is their turn.
- When the active element is clicked and becomes `.viewed`, the next `data-clickOrder` in sequence becomes active.

Example CSS for visual feedback:

```css
/* Out-of-order items are visible but not interactive */
.ic-locked {
    pointer-events: none;
    opacity: 0.4;
    cursor: default;
}

/* Current item that the user should interact with */
.ic-active {
    pointer-events: auto;
    cursor: pointer;
}
```

### 3. Non-click Interactions with `.noClick`

Some requirements might not be triggered via a direct click—for example:

- A modal that must be opened and closed.
- A tooltip that is considered "viewed" when hovered.
- An animation that must finish.

For these, you can still mark them as `.notViewed` but **prevent** `InteractionCheck` from attaching a click handler by adding `.noClick`:

```html
<div id="safetyModalTrigger"
     class="notViewed noClick"
     data-clickOrder="2">
  This content must be viewed, but is controlled elsewhere.
</div>
```

- `InteractionCheck` **counts** this element as a required interaction.
- It does **not** add its own click handler.
- Your own custom code is responsible for flipping it to `.viewed` when appropriate.

Example of manually marking it viewed:

```js
$("#safetyModalTrigger")
  .removeClass("notViewed")
  .addClass("viewed");

interactionCheck.checkInteractions();
```

This pattern integrates nicely with tooltips, dialogs, and custom animations.

---

## How `checkForNotViewed()` Works

### Main Flow

1. Collect all elements with `.notViewed`:
   ```js
   const $allNotViewed = $(".notViewed");
   ```

2. If none exist:
   - Immediately calls `this.interface.turnOnNextButton()`.
   - Returns early.

3. If any `.notViewed` exist:
   - Calls `this.interface.turnOffNextButton()` to prevent navigation.
   - Filters down to clickable items (those **without** `.noClick`):
     ```js
     const $clickableNotViewed = $allNotViewed.not(".noClick");
     ```
   - Attaches a namespaced click handler (`.interactionCheck`) to each clickable element:
     - Prevents multiple handlers from stacking by calling `.off(".interactionCheck")` first.
     - On click:
       - If the element is ordered (has `data-clickOrder`) but **not** active (`.ic-active`), the click is ignored.
       - Otherwise, the element is marked `.viewed`, the order state is recalculated, and `checkInteractions()` is called.
       - For **real** anchors (`<a href="http://...">`), navigation is allowed (the browser follows the link).
       - For fake links (`href="#"` or `javascript:void(0)`) or non-anchor elements, the default behavior is prevented.

4. Finally, it calls `_updateClickOrderState()` to ensure the correct ordered element is marked active.

---

## `_updateClickOrderState()` Details

This helper enforces the **click order** for elements that have `data-clickOrder`.

Steps:

1. Clear out previous state on clickable ordered items:
   ```js
   $("[data-clickOrder]").not(".noClick")
       .removeClass("ic-active ic-locked");
   ```

2. Collect all `.notViewed` elements that have `data-clickOrder` and are not `.noClick`:
   ```js
   const $orderedNotViewed = $(".notViewed[data-clickOrder]").not(".noClick");
   ```

3. If none exist, there is no ordered constraint to enforce.

4. Otherwise, find the **smallest** `data-clickOrder` value among them — this becomes the next active interaction.

5. Apply classes:
   - The element with the smallest `data-clickOrder` gets `.ic-active`.
   - All other ordered `.notViewed` elements get `.ic-locked`.

This allows a clean “Step 1, Step 2, Step 3…” workflow, even across mixed element types (buttons, divs, links, etc.).

---

## `checkInteractions()`

This method is simple but important:

```js
checkInteractions() {
    if ($(".notViewed").length === 0) {
        this.interface.turnOnNextButton();
    }
}
```

You should call `checkInteractions()` whenever an interaction is completed **outside** of the automatic click handlers—for example, from:

- A tooltip rollover (`handleToolTipHover()` in your tooltip class).
- A modal close event.
- An animation completion callback.

Example:

```js
// From another class, after some interaction completes:
$("#someRequiredThing")
  .removeClass("notViewed")
  .addClass("viewed");

interactionCheck.checkInteractions();
```

---

## Integration Example

### JS Setup

```js
const courseInterface = {
  turnOffNextButton() {
    $("#btnNext").prop("disabled", true);
  },
  turnOnNextButton() {
    $("#btnNext").prop("disabled", false);
  }
};

const interactionCheck = new InteractionCheck(course, courseInterface);

// Call after the page content is fully loaded / rendered
$(function () {
  interactionCheck.checkForNotViewed();
});
```

### HTML Example

```html
<!-- Step 1: must be clicked first -->
<div class="notViewed" data-clickOrder="1">
  Read this important message.
</div>

<!-- Step 2: external link that must be clicked second -->
<a href="https://google.com"
   class="notViewed"
   data-clickOrder="2"
   target="_blank">
  Visit Google
</a>

<!-- Extra interaction: must be completed but handled by another script -->
<div id="tipArea" class="notViewed noClick">
  Hover over the tooltip icon to complete this requirement.
</div>
```

In your tooltip handling code, you might do:

```js
handleToolTipHover($target) {
  if ($target.is("#tipArea")) {
    $target.removeClass("notViewed").addClass("viewed");
    interactionCheck.checkInteractions();
  }
}
```

---

## Best Practices

- Always add `.notViewed` to any element that must be completed before advancing.
- Use `data-clickOrder` only when you **need** strict sequencing; leave it off for interactions that can be done in any order.
- Use `.noClick` for elements where the completion is controlled by **other logic** (modals, tooltips, animations).
- Call `checkForNotViewed()` after your page’s interactive content has been rendered.
- Call `checkInteractions()` any time you manually flip an element from `.notViewed` to `.viewed`.

This pattern keeps your course logic consistent and gives you a single, centralized place (`InteractionCheck`) to manage “is the learner allowed to go to the next page yet?”.
