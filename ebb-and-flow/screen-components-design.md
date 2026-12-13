# Screen Components Definition

A document collecting the standard shapes of reusable screen components for spaces. It covers components that are used as needed, and a space that uses one of these components references this document. Rules shared by all spaces live in the space common design document (space-common-design.md) and are not repeated here.

## Popups

### Common

- A popup appears in the center of the screen.
- The popup's backdrop is not built as a button element.

### For input

- Add and edit forms are shown as popups. How a form with many fields is shown is decided in the individual spec of the space that uses it.
- Tapping outside the frame also closes the popup.
- When the user tries to close it with unsaved input still present, a confirmation popup is shown.
- It has two controls, the "Save" button and the close action. To leave without saving, close it with the close action.
- The save button sits at the bottom center of the popup.
- The close action is placed at the top right of the popup. Its accessible name is a detailed name that identifies what is being closed.
- How input fields are arranged (such as in a single vertical column) is not part of this pattern. Each space decides it according to the kind and size of its inputs.

### For confirmation

- For deletion, a confirmation popup is shown.
- Its buttons put the action (such as Delete) on the left and Cancel on the right.
- Tapping outside the frame does not close it. It is closed by choosing a button.

## Deadline-near block

- A block that shows items with a near deadline at the very top of the page. Only a space that uses it references it.
- Items whose deadline is near (a guide is within one week) are shown as panels, several panels when there are several items. When nothing falls within one week, the single nearest item is shown.
- Each panel shows only the kind, the category chip, the title, the image when there is one, the countdown, and a link to the source information.
- The block is collapsible, and it starts closed. When closed, only the heading and the count are visible.
- The highlighted color surface is made exactly the same size as the card below it.

## Tabs and frames

- When tabs are used, they come as a set with a framed surface. The tabs ride on top of (outside) the frame, with the selected tab appearing merged into the frame.
- What this pattern fixes is the shape; colors are chosen to the user's taste.

## Color scheme

- Choose one accent color and use it consistently across borders, buttons, bars, badges, and the like.
- In dark mode, tint the background toward the accent color.
- Contrast in dark mode is produced by brightening the displayed side (the frame and the selected tab).
