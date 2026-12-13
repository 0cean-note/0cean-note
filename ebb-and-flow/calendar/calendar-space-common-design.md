# Common Definition for Calendar Spaces

Rules shared by spaces that have a calendar (event calendars, record calendars, and the like), covering the calendar and the displays that follow from it. Rules shared by all spaces live in the space common design document (space-common-design.md) and are not repeated here. The format of the calendar component itself follows the calendar format definition (calendar-format-design.md).

## Calendar

- The format follows the calendar format definition.

## Filters

- The category filter chips sit below the calendar.
- The chips are displayed small and compact.

## List

- The list sits below the calendar and is narrowed to items that fall within the displayed week or month.
- The list heading follows the display unit, such as events of this week or events of this month, and the count is shown next to it in a pale color. Other section headings use the same size and spacing.
- While a date is selected, only that day's items are shown, and the period list is hidden. Switching the display unit (week and month) clears the selection and returns to the list. Moving to the previous or next week does not clear the selection. Moving to the previous or next month while in month view clears the selection and returns to the month list.
- In the detail shown while a date is selected, swiping left or right moves to the previous or next day.
- When an image is shown, its size is decided by each space.
