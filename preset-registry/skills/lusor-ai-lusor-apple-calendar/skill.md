---
name: apple-calendar
description: Add one event to Apple Calendar on iPhone, timed or all day, and prove it saved exactly once. Use when the task asks to create or schedule an event on a date, or to check whether a day already has one.
keywords: [calendar, apple calendar, ios, event, all day, repeat, schedule, duplicate]
platform: ios
bundle_id: com.apple.mobilecal
author: rohitsux
---

# Add one event to Apple Calendar

Use only for an explicit request about a calendar event. You need a title and a date, and a timed event also needs a start time; ask if any is missing. Calendar data is private, so report only the event you were asked about, never other entries. Never fill `Location or Video Call` or add an invitee, because that can send mail. Stop for a shared or subscribed calendar, an account change, or any request to delete.

If a permission prompt covers the app, stop and ask the user which answer they want. A cold start shows a notification prompt and then a location prompt, and the app reads as `com.apple.springboard` until both are answered. The answers sit in a different order in each prompt, so match the one the user chose by its label, never by its position.

## Target ids, not refs

Refs move here for reasons that are invisible on screen. Typing a title inserts a `Clear text` button and shifts every later ref by one, leaving the field shifts them back, opening a date or time picker rewrites or removes the rows below it, and the `All-day` switch collapses both date rows. A ref captured before any of that stays valid and points at the wrong element. Always pass `seq` with a ref; without it the staleness check is skipped and the wrong element is tapped with no error.

Use the stable ids instead. On the day, month and year views: `add-plus-button`, `searchbar-button`, `BackButton`, `today-button`, `calendars-button`, `toggle-month-view`, `toggle-day-list-view`, `current-month-year`. In the editor: `title-field`, `add-button` for Done, `cancel-button`, `all-day-switch`, `start-date-picker-cell`, `end-date-picker-cell`, `repeat-cell`, `calendar-selection-cell`, `alert-cell`, `travel-time-cell`. A saved event is `event-shown:` followed by its title. Each repeat option is `repeat-item:` followed by `never`, `every-day`, `every-week`, `every-two-weeks`, `every-month`, `every-year` or `custom`.

`BackButton` is labeled with what it returns to, such as `Jan 2027` or `5 Jan`, never `Back`, and it moves up one level through event, day, month, year. The date and time buttons inside a date cell have no id, so reach those by label and pick between the two identical ones by index, where the first is the start.

## Check before writing

1. Open the month view with the button at the top left, labeled with the month. Every day button carries its own count as a value, reading `No events`, `1 event` or `2 events`. Read the target day there. Do not scan the day view's hour grid, which spans three screens and shows all day events above it rather than in it.
2. A count can come from a calendar the user did not create. Open the day and read the event label, which reads title, then a time range or `All day`, then `Repeats` when it recurs, then the calendar name. Leave anything from a holiday or other subscribed calendar alone, and do not report its contents.
3. If an event with the requested title is already on that day, report it and stop. If the same title sits on a nearby day, ask before writing.

## Add the event

1. Tap `add-plus-button`. The editor opens over the view behind it, which stays in the tree with its own `Add`, `Today` and hour rows. Work only inside the editor. Its first ref depends on the view behind it, so do not assume a fixed offset.
2. Always set the date, and set it before the title so the title's `Clear text` button cannot shift it. The editor's own default date comes from where the month view happens to be scrolled, not from the day you selected, so never keep it. Tap the date button in `start-date-picker-cell`, taking the first of the two identical date labels. Move with `Next Month` or `Previous Month`, then tap the full day label such as `Monday, 11 January`. The view behind the editor carries the same day labels: the one in the picker has no value, while the one in the month view behind it carries an event count as its value. Take the one with no value and confirm the month heading first.
3. Collapse the date grid by tapping that same date button again. While it is open the time button is gone from the tree and the rows below it cannot be tapped.
4. For an all day event, tap `all-day-switch` and check it reads `1`. Both date rows lose their time button and the control renames to `Date Picker`.
5. For a timed event, tap the start time button, then set each wheel by typing its value, the hour, then the minutes, then `AM` or `PM`. Typing a wheel is reliable; swiping one is not. Ends follows Starts and keeps the gap, so touch it only when a different length was asked for. A narrow space sits before `AM` and `PM`, so normalize whitespace before comparing a time.
6. To repeat, collapse any open picker, tap `repeat-cell`, then tap the option by its id. The collapsed row and the open list both show `Never`, so a label match there is ambiguous. Check that `repeat-cell` now reads the option you chose.
7. Type the title into `title-field` last, addressing it by that id rather than a ref. Done stays disabled until a title exists, so it becoming enabled confirms the title landed.
8. Read back the title, date, time and repeat value, then tap `add-button` once.

## Verify

1. Saving returns to the view you opened the editor from, unchanged, and never to the event's own date, so a future event is not on that screen. Seeing nothing there does not mean the save failed. Never add again from it.
2. Open the month view, read the target day's count, then open that day and confirm exactly one event with the requested title and time, and `All day` where that was asked. For a repeat, check the count on the next two matching days too.
3. An event low in the hour grid sits under the bottom toolbar, and a tap aimed at its middle lands on the toolbar and reports success while doing nothing. The same happens to a month cell scrolled part way off the top. An id does not help here, because the tap still goes to the middle of the element it found, so scroll the target clear of both edges and only then tap it.
4. A reported success means the tap was sent, not that the app acted. Read fresh state after every transition and confirm the change before moving on. On `stale_ref`, use the returned screen and its current `ref` and `seq`; the status bar clock alone changes `seq` once a minute, so a screen that looks identical can still refuse a ref.
