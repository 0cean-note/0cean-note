# Screen Components Definition

A document collecting the standard shapes of reusable screen components for spaces. It covers components that are used as needed, and a space that uses one of these components references this document. Rules shared by all spaces live in the space common design document (space-common-design.md) and are not repeated here.

## Popups

- A popup appears in the center of the screen.
- It has two buttons, "Save" and "Close". To leave without saving, close it with "Close".
- The save button sits at the bottom center of the popup.
- Tapping outside the frame also closes the popup.
- Only for deletion, a confirmation popup is layered on top. Its buttons are "Cancel" and "Delete".
- How input fields are arranged (such as in a single vertical column) is not part of this pattern. Each space decides it according to the kind and size of its inputs.

## Tabs and frames

- As one option for switching views, tabs can ride on top of (outside) a frame, with the selected tab appearing merged into the frame.
- What this pattern fixes is the shape; colors are chosen to the user's taste.

## Color scheme

- Choose one accent color and use it consistently across borders, buttons, bars, badges, and the like.
- In dark mode, tint the background toward the accent color.
- Contrast in dark mode is produced by brightening the displayed side (the frame and the selected tab).
