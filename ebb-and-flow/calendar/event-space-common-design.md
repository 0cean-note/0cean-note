# Common Definition for Event Spaces

Rules shared by spaces that handle events with a holding period or a deadline. The basics of how the calendar links to the rest of the screen follow the common definition for calendar spaces (calendar-space-common-design.md), and the format of the calendar component itself follows the calendar format definition (calendar-format-design.md).

## How events are shown

- Items are split by role: the upcoming list shows only items whose milestone (a start, an end, a deadline, a release date, and similar points) falls in the period, and the ongoing list gathers items whose period is still continuing into a separate section, shown only once. The same item never appears in both lists.
- An event that meets the conditions of both upcoming and ongoing is shown as ongoing, with priority.
- In the detail shown when a day is tapped, only items that start or end on that day are shown. An item that is merely in the middle of its period on that day is not repeated under a separate heading.
- Detailed text (descriptions) is not shown in the list. Keeping it as data is fine, but the display goes only as far as the kind badge, the title, the schedule, the countdown, and a link to the source information.

## Events with no fixed date

- An item whose exact date is not yet known but whose month is known is gathered by month into a dedicated section, such as one for items with no fixed release date. It is not mixed into the calendar dots or the countdowns. When its date is fixed later, the month row is replaced by the fixed row.
