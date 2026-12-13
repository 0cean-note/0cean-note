# Calendar Format Definition

This document defines the display format of the calendar component itself. Wherever a calendar is used in a space, it follows this format. Sizes and spacing are decided by each space that uses it; this definition gives the shapes and how they align.

This definition also applies to each space's individual spec where relevant. When a space differs on some point, its individual spec writes only that difference, and it does not repeat the contents of this definition.

## Display unit

- Week view and month view can be switched. The toggle order is unified as week, then month.
- The default display unit is decided by each space that uses the calendar.
- Swiping left or right also switches the week or month, linked to the display unit. It reacts only to a clearly horizontal movement, so that it is not mistaken for vertical scrolling or a tap.
- Movement is also possible with the previous and next buttons and with the today / this week (this month) button.

## Header

- The heading has two lines: the year on the first line (small, bold), and the period on the second line (larger than the year, bold). The period uses slash separators and shows no weekday names, because the weekdays appear on the grid side. In week view it looks like 2026/11/29-12/5, and in month view it shows the whole month, like 2026/12/1-12/31.
- The layout is a single row: a date block on the left (the year line plus the period line), and a control group on the right. The whole row is aligned to the top, with a gap between the date block and the control group.
- The control group is ordered as follows: the previous button, the this week / today button, the next button, and the week / month toggle. The group sits slightly lower than the date block, and the toggle sits slightly apart from the other buttons.
- The controls in the group are aligned to the same height. The week / month toggle is aligned by the height including its outer frame.
- The previous and next buttons are round buttons holding a chevron mark. Text arrows are not used. Their size matches the other buttons in the header row, and the chevron's size follows the button's size.
- The this week / today (this month) button is pill-shaped, with small, bold text and horizontal padding that fits the text. Its height matches the other buttons in the header row.
- The week / month toggle buttons use small, bold text, matching the this week / today button. The toggle's outer frame is fully rounded, with a little padding inside.
- The page's overall horizontal padding and maximum width are decided to fit each space's screen.

## Grid

- The frame is a rounded surface with padding inside. The legend is also kept inside the frame.
- The week starts on Sunday.
- The weekday row is small, bold, and centered. Sunday and Saturday use different colors.
- A cell is tall enough to hold its marks, has rounded corners, and is aligned to the top inside. The date number is larger than the weekday row.
- The date number shows the day only, unified across the grid, and no month prefix such as 12/ is added at the start of a week or at a month boundary, because it is clear from context.
- In month view, days of the previous and next months are not shown, and the grid is filled with blank cells so that only the days of the current month appear.
- Today is filled with the accent color, as the strongest mark. A selected day other than today is shown with an accent-color ring (an inner ring), a mark one step weaker than the fill. When today is selected, today's fill takes priority.
- A day whose deadline is near may carry a frame (an inner ring). That frame stays visible even while the day is selected, drawn in a color that remains visible on top of the selected background.
- Marks for events, ratings, and similar items are shown inside the day cell as dots. The meaning and the number of marks are decided by each space. For example, one dot per kind, two dots for health and mood ratings, or one dot for a release date. The size of the dots and the height and spacing of the mark area are kept unified.

## Legend

- The legend is kept inside the calendar frame, below the grid and inside the border. Inside the frame, a thin divider line is drawn above it, with a little space.
- The legend text is small, and its dots are slightly larger than the marks inside the cells.
- The legend is kept brief, and no supplementary explanation is attached to it.

## Linkage with the list

- The list below the calendar is narrowed to items that fall within the displayed week or month.
- The list heading follows the display unit, such as events of this week or events of this month, and the count is shown next to it in a pale color. Other section headings use the same size and spacing.
- While a date is selected, only that day's items are shown, and the week or month list is hidden. Switching the week or month clears the date selection and returns to the week or month list.

## Date notation

- Dates are unified to slash separators, such as 2026/12/5, rather than a year-month-day form.
- Where a date is shown on its own, a weekday may be shown, such as 12/8 (Tue).
- A month on its own is written in the form 2026/12.
