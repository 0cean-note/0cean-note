# Common Definition for Calendar Spaces

This document defines the overall structure and display rules shared by spaces that have a calendar, such as event calendars and record calendars. The format of the calendar component itself follows the calendar format definition. When a new calendar space is made, building it along this definition keeps the look and the feel of operation unified across spaces.

## Overall structure (top to bottom)

1. **Deadline-near block** (only in spaces that need it)
   - It sits at the very top of the page.
   - Items whose deadline is near (a working guide is within one week) are shown as panels, several panels when there are several items. When nothing falls within one week, the single nearest item is shown.
   - Each panel shows only the kind, the category chip, the title, the image when there is one, the countdown, and a link to the source information. Detailed text such as date ranges and sources is not shown.
   - The block is collapsible, and it starts closed. When closed, only the heading and the count are visible.
   - The highlighted color surface is made exactly the same size as the card below it, with no overflow or misalignment.
2. **Calendar**
   - The format follows the calendar format definition.
3. **Filters**
   - The category filter chips sit below the calendar.
   - The chips are displayed small and compact.
4. **List**
   - The list sits below the calendar and is narrowed to items that fall within the displayed week or month.
   - Items are split by role. The upcoming list shows only items whose milestone (a start, an end, a deadline, a release date, and similar points) falls in the period, and the ongoing list gathers items whose period is still continuing into a separate section, shown only once. The same item never appears in both lists.
   - In the detail shown when a day is tapped, only items that start or end on that day are shown. An item that is merely in the middle of its period on that day is not repeated under a separate heading.
   - While a date is selected, only that day's items are shown, and the period list is hidden. Switching the period clears the selection and returns to the list.
   - An item whose exact date is not yet known but whose month is known is gathered by month into a dedicated section, such as one for items with no fixed release date. It is not mixed into the calendar dots or the countdowns. When its date is fixed later, the month row is replaced by the fixed row.
   - Detailed text (descriptions) is not shown in the list. Keeping it as data is fine, but the display goes only as far as the kind badge, the title, the schedule, the countdown, and a link to the source information.
5. **Update row at the very bottom**
   - The layout is unified as a single row, with the last updated (last fetched) text at the left edge and the update button at the right edge.
   - The update row is fixed at the very bottom of the screen, so that it stays visible while scrolling. The body side keeps bottom padding equal to the bar's height, so that the end of the body is not hidden behind the fixed bar.
   - No update note (a text summarizing what an update did) is displayed.
   - No footnote such as a list of sources is placed here, because the link on each row is enough and showing both would be a duplication.
   - The update button has the same appearance in every space: a pill filled with the accent color, bold, with padding of roughly 16px horizontal and 8px vertical. The label shown while it is pressed is also unified as an updating label.

## Image rules

- An image is displayed from a copy fetched and stored inside the space, never by hotlinking an external URL, so that the display survives link rot.
- An image is attached only when a representative image was actually confirmed, on a product page or a similar source. When only a logo or a banner exists, the item is left without an image rather than filled in forcibly.
- A row without an image does not render a broken image, and the image frame itself is not rendered from the start.
- The image size is decided by each space. In a space where the owner chooses by looking at the product itself, the image is shown large, across the full width at the top of the card, as with cosmetics.
- When an image is stored, its completeness is checked so that the data is not cut off partway, and a broken image is not stored.

## Other shared rules

- The main content sits at the top so what the owner wants to see is seen first, and management displays (the update button, the last updated time, and similar items) sit at the bottom.
- Explanatory text is kept to a minimum. On a screen for the owner alone, no supplementary notes about the spec are placed when remembering them is enough.
- Sections are basically separated without divider lines, using spacing instead. Spacing stays compact overall.
- Operations such as swiping may themselves remain, but no explanation of them is displayed.
