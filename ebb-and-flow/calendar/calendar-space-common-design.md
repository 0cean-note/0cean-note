# Common Definition for Calendar Spaces

Rules shared by spaces that have a calendar (event calendars, record calendars, and the like), covering the calendar and the displays that follow from it. Rules shared by all spaces live in the space common design document (space-common-design.md) and are not repeated here. The format of the calendar component itself follows the calendar format definition (calendar-format-design.md).

## Calendar

- The format follows the calendar format definition.

## Filters

- The category filter chips sit below the calendar.
- The chips are displayed small and compact.

## List

- The list sits below the calendar and is narrowed to items that fall within the displayed week or month.
- Items are split by role: the upcoming list shows only items whose milestone (a start, an end, a deadline, a release date, and similar points) falls in the period, and the ongoing list gathers items whose period is still continuing into a separate section, shown only once. The same item never appears in both lists.
- In the detail shown when a day is tapped, only items that start or end on that day are shown. An item that is merely in the middle of its period on that day is not repeated under a separate heading.
- While a date is selected, only that day's items are shown, and the period list is hidden. Switching the period clears the selection and returns to the list.
- An item whose exact date is not yet known but whose month is known is gathered by month into a dedicated section, such as one for items with no fixed release date. It is not mixed into the calendar dots or the countdowns. When its date is fixed later, the month row is replaced by the fixed row.
- Detailed text (descriptions) is not shown in the list. Keeping it as data is fine, but the display goes only as far as the kind badge, the title, the schedule, the countdown, and a link to the source information.
- When an image is shown, its size is decided by each space.
