# Calendar Format Definition

This document defines the display format of the calendar component itself. Wherever a calendar is used in a space, it follows this format. The values are the dimensions unified in the current implementation.

This definition also applies to each space's individual spec where relevant. When a space differs on some point, its individual spec writes only that difference, and it does not repeat the contents of this definition.

## Display unit

- Week view and month view can be switched. The toggle order is unified as week, then month.
- The default display unit is decided by each space that uses the calendar.
- Swiping left or right also switches the week or month, linked to the display unit. It reacts only to a clearly horizontal movement, so that it is not mistaken for vertical scrolling or a tap.
- Movement is also possible with the previous and next buttons and with the today / this week (this month) button.

## Header

- The heading has two lines: the year on the first line (11px, bold), and the period on the second line (15px, bold). The period uses slash separators and shows no weekday names, because the weekdays appear on the grid side. In week view it looks like 2026/11/29-12/5, and in month view it shows the whole month, like 2026/12/1-12/31.
- The layout is a single row: a date block on the left (the year line plus the period line), and a control group on the right. The whole row is aligned to the top (items-start), with gap-2 between the date block and the control group.
- The control group is ordered as follows: the previous button, the this week / today button, the next button, and the week / month toggle. The group as a whole uses gap-1, sits slightly lowered with pt-0.5, and the toggle has ml-0.5.
- The previous and next buttons are fixed 28px round buttons (28px high and wide) holding a 12px chevron mark (stroke width 2.4). Text arrows are not used.
- The this week / today (this month) button is pill-shaped, with horizontal padding px-2.5 and vertical padding py-0.5, and its text is text-xs and bold.
- The week / month toggle buttons use horizontal padding px-2.5, with text-xs and bold text. The toggle's outer frame is fully rounded with inner padding p-0.5.
- The page's overall horizontal padding is px-5, and the maximum width is around max-w-2xl.

## Grid

- The frame is a rounded surface (rounded-2xl) with inner padding p-3. The legend is also kept inside the frame.
- The week starts on Sunday.
- The weekday row is 11px, bold, and centered, and each cell uses py-1. Sunday and Saturday use different colors.
- A cell has a minimum height of 44px, rounded corners (rounded-lg), top alignment inside, and py-1. The date number is text-sm.
- The date number shows the day only, unified across the grid, and no month prefix such as 12/ is added at the start of a week or at a month boundary, because it is clear from context.
- In month view, days of the previous and next months are not shown, and the grid is filled with blank cells so that only the days of the current month appear.
- The selected day is filled with the accent color, and today is shown with a pale warm surface.
- A day whose deadline is near may carry a frame (an inner ring). That frame stays visible even while the day is selected, drawn in a color that remains visible on top of the selected background.
- Marks for events, ratings, and similar items are shown inside the day cell as dots (6px). The meaning and the number of marks are decided by each space. For example, one dot per kind, two dots for health and mood ratings, or one dot for a release date. The height and spacing of the mark area are kept unified.

## Legend

- The legend is kept inside the calendar frame, below the grid and inside the border. Inside the frame, a thin divider line is drawn above it, with mt-2 and pt-2.
- The legend text is 11px, and its dots are 8px.
- The legend is kept brief, and no supplementary explanation is attached to it.

## Linkage with the list

- The list below the calendar is narrowed to items that fall within the displayed week or month.
- The list heading follows the display unit, such as events of this week or events of this month, and the count is shown next to it in a pale color. Other section headings use the same size and spacing.
- While a date is selected, only that day's items are shown, and the week or month list is hidden. Switching the week or month clears the date selection and returns to the week or month list.

## Date notation

- Dates are unified to slash separators, such as 2026/12/5, rather than a year-month-day form.
- Where a date is shown on its own, a weekday may be shown, such as 12/8 (Tue).
- A month on its own is written in the form 2026/12.
