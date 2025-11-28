# modalWindow Class Documentation

## Overview

The **modalWindow** class provides a reusable, shared modal dialog
system built on jQuery UI.\
It is designed to work seamlessly with the existing **InteractionCheck**
class, which manages click order, interaction completion, and
Next-button logic in the WBT framework.

The key purpose of this class is to: - Display modal content using a
**single shared dialog box**. - Inject dynamic content, title, width,
height, and optional CSS classes per modal trigger. - Notify
`InteractionCheck` when a modal has been viewed.

This version **does NOT track order internally**.\
Instead, ordering and locking are handled entirely by
**InteractionCheck** via:

-   `.notViewed`
-   `.viewed`
-   `.noClick`
-   `data-clickOrder`
-   `.ic-active`
-   `.ic-locked`

------------------------------------------------------------------------

## Requirements

The following libraries must be included on the page:

``` html
<script src="https://code.jquery.com/jquery-3.7.1.min.js"></script>
<script src="https://code.jquery.com/ui/1.13.2/jquery-ui.min.js"></script>
<link rel="stylesheet" href="https://code.jquery.com/ui/1.13.2/themes/base/jquery-ui.css" />
```

------------------------------------------------------------------------

## HTML Structure

### 1. Shared Modal Dialog

This dialog is reused for **every** modal window on the page.

``` html
<div id="modalDialog" title="Info" style="display:none;">
  <div class="tip-body"></div>
</div>
```

### 2. Modal Trigger

Each modal trigger must include: - `.modalWindow` - `.notViewed` -
`.noClick` - `data-clickOrder` (if it is part of an ordered sequence) -
Optional configuration

Example:

``` html
<button id="introModal"
        class="modalWindow notViewed noClick"
        data-clickOrder="1"
        data-width="500"
        data-height="300"
        data-modaltitle="Welcome"
        data-modalclass="modal-intro">
  Open Intro Modal
</button>
```

### 3. Modal Content Template

Each modal trigger must have a corresponding hidden content block:

``` html
<div id="introModal-dialog" style="display:none;">
  <h2>Welcome to the Course</h2>
  <p>This is the intro content for the modal window.</p>
</div>
```

------------------------------------------------------------------------

## JavaScript Initialization

``` js
$(function () {
  const interactionCheck = new InteractionCheck(course, uiInterface);

  // Scan page for interactions
  interactionCheck.checkForNotViewed();

  // Initialize modal system
  const mw = new modalWindow(interactionCheck);
  mw.addModal();
});
```

------------------------------------------------------------------------

## How the modalWindow Class Works

### 1. Shared Dialog Initialization

On `.addModal()`, the class: - Locates `#modalDialog` - Initializes it
as a jQuery UI dialog - Sets default width, height, and Close button

### 2. Trigger Wiring

Every `.modalWindow` element is wired with: - A click handler -
Animation "nudge" for locked items - Dynamic injection of:

  Attribute           Purpose
  ------------------- ---------------------------------------------
  `data-width`        Modal width
  `data-height`       Modal height
  `data-modaltitle`   Dialog title
  `data-modalclass`   Extra CSS class added to `.tip-body`
  `id="name"`         Connects trigger to `#name-dialog` template

### 3. Respecting InteractionCheck Locking

A modal will **not open** if: - It has `data-clickOrder` - And it is
**not** `.ic-active`

Instead, it plays a small `.nudge` animation.

### 4. Marking the Modal as Viewed

When the user closes the dialog:

``` js
interactionCheck.elementViewed($trigger);
```

This: - Removes `.notViewed` - Adds `.viewed` - Recalculates page
interaction state - Allows Next button if all interactions are complete

------------------------------------------------------------------------

## CSS Notes

You may style modals globally:

``` css
#modalDialog .tip-body {
  padding: 20px;
}
```

You may also style modals individually using `data-modalclass`:

``` css
.modal-intro {
  background: #eef8ff;
  color: #003a5c;
}
```

------------------------------------------------------------------------

## Summary

The **modalWindow** class provides:

-   A single, reusable jQuery UI modal dialog
-   Fully dynamic modal content
-   Automatic communication with InteractionCheck
-   No internal ordering logic

All ordering and "unlocking" behavior is now a clean responsibility of
**InteractionCheck**, making the modal system modular and easy to
expand.

------------------------------------------------------------------------

## Version

**modalWindow documentation -- Generated automatically**
