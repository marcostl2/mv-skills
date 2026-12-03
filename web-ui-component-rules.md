# Web UI Component Rules

Follow these instructions when building, editing, or reviewing the components below. Use them alongside [Web UI Rules](web-ui-rules.md). Reuse existing components where they meet the interaction rules and keep the product's own visual tokens, terminology, locale, and data contracts. Apply the same behavior to native controls and custom components. Check the rendered interaction across mouse, keyboard, and touch where applicable.

## Form fields

### 1. Time input

Use direct time entry in `HH:mm`. Accept typing and pasting with or without the colon. Advance from hours to minutes when the hours are complete, and let the user move back to correct them. Offer the numeric keyboard on touch devices and validate the complete time against any configured bounds.

Omit the time dropdown and picker trigger. If you show a clock icon, use it as a decorative cue outside the tab order. Reuse the same time editor in date-and-time fields.

**Example.** Typing or pasting `0830` produces `08:30`. If users must choose from available appointment slots, use a separate slot selector with the available times.

### 2. Number input

Use direct entry and hide the native increment and decrement buttons. Keep wheel gestures available for scrolling the page or panel. A wheel gesture over the input, including while focused, preserves the value, focus, and editing position. Support typing and pasting, choose the appropriate touch keyboard, and validate the permitted range and decimal precision.

**Example.** Set a daily limit to `25`, leave the input focused, then scroll up and down over it. The page scrolls and the field still contains `25` with focus intact.

### 3. Quantity selector

Use a dedicated minus and plus control when adjusting a quantity one unit at a time is part of the task. Keep the value directly editable. Name both actions accessibly and disable each button at its corresponding limit. Apply the number input's wheel behavior to the editable value.

**Example.** With a minimum of one item, the minus button becomes disabled at `1`.

### 4. Date and date range

Let users type a date or pick it on a calendar. Use one range calendar for a period and distinguish the start, end, and intermediate days. Support a single-day range and respect availability and date limits. Confirm a date-only range once both endpoints are selected when the field applies immediately. When entering a date and time range, give users a way to confirm the complete interval together.

**Example.** A reporting filter uses a date-only range. A maintenance window also asks for start and end times.

### 5. Currency input

Keep the currency symbol or code visible. Format according to the locale while allowing intermediate values, including an empty field and a decimal separator awaiting fractional digits. Preserve the editing position during formatting and accept pasted values. Keep an empty value distinct from zero.

**Example.** In an English (US) price filter, typing `1200` displays `1,200`. The user can append `.50` or correct a digit in the middle without the caret jumping to the end.

### 6. Phone number and identifiers

Store digit-based identifiers as text so leading zeros survive. Use a numeric keyboard for digit-only values and preserve letters in formats that allow them. For international phone numbers, let users search for a country by name or calling code and apply the matching format. When a pasted international number identifies a country unambiguously, update the country and national number together.

**Example.** A postal code such as `02108` keeps all five digits through editing and submission.

### 7. Password input

For sign-in, use a password field with a show and hide action that preserves the caret or selection. For password creation or changes, show the criteria enforced by the form when they help the user complete it.

**Example.** If the form requires at least 12 characters, show that requirement while the user chooses a password.

### 8. Verification code

Use one editable field even if the code is displayed as separate cells. Accept pasting the full code, preserve leading zeros, and let the user correct an individual character. Strip only the visual separators allowed by the code's format. Show verification feedback near the field.

**Example.** Pasting `012-345` into a six-digit verification field fills it with `012345`.

### 9. Textarea

Start a standard multiline field at three lines. Grow as the user types or pastes and shrink back to the starting height as content is removed. Use a fixed height with internal scrolling when expansion would make the layout harder to use.

**Example.** A notes field in a form expands as needed. A notes field in a short side panel can scroll internally.

## Selection and navigation

### 10. Select

Show the selected label when the control is closed. Inside the menu, use descriptions, icons, or logos when they help distinguish choices. Keep the selection indicator in a consistent position and distinguish it from keyboard focus and hover. For a clearable optional field, let the user clear the value without opening the menu.

**Example.** A view selector can describe List and Calendar in the menu and display just the chosen label when closed.

### 11. Autocomplete

Use searchable suggestions for long lists or similar names. Add context to disambiguate matching labels. Enter accepts the active suggestion. Escape closes the list and preserves typed text. When the field supports free-text search and no suggestion is active, Enter submits the query. Keep loading and empty results distinct when suggestions are fetched.

**Example.** For two places named Springfield, show the state alongside each name.

### 12. Tags and recipients

Show each confirmed value as a removable tag. For recipient fields, support pasting multiple addresses, accept common separators, and ignore duplicates. Keep invalid values in the draft for correction. With an empty draft, Backspace may remove the last tag when that shortcut is part of the component.

**Example.** Pasting a list of email addresses creates tags for the valid entries and leaves any invalid address available to edit.

### 13. Group checkbox

Use an indeterminate mark on the parent checkbox when some eligible items are selected. Update it as individual items change. In paginated lists, make the scope of bulk selection explicit and keep unavailable items outside the action.

**Example.** Use “Select all 25 on this page” for an action that selects the eligible rows on the current page.

### 14. Underline tabs

Keep the background transparent in hover and selected states. Use the underline to show the active tab and retain a visible focus treatment independent of the underline.

**Example.** When Details is active and Activity has keyboard focus, Details keeps its underline and Activity shows the focus indicator.

### 15. Sortable tables and pagination

Cycle a sortable column through ascending, descending, and unsorted. On the third activation, restore the default order while retaining filters and selected rows. Sort by the underlying number or date even when cells display a formatted value. Communicate the current sort direction visually and to assistive technology.

In compact pagination, show the current page and total pages with previous and next controls. Disable navigation in the direction that has reached its limit.

**Example.** Sort dates chronologically even when they display month names. At narrow widths, use “Page 3 of 12” with Previous and Next.

## Feedback components

### 16. Copy field

Show “Copied” on or beside the control after the clipboard operation succeeds. Keep the icon and feedback in the same space where possible, and keep the source value selectable for manual copying.

**Example.** A reference field swaps the copy icon for a check after a successful copy and offers manual copying if the clipboard is unavailable.

### 17. File upload

Show progress for each file. If a file fails, provide its recovery action on the same row. When the attachment is available and the row already communicates that state, show its name and size. Reserve status labels and icons for states that need explanation.

**Example.** An attachment can show “Uploading 60%,” then “Upload failed · Retry” if it fails. A ready attachment can display `brief.pdf` and `240 KB`.

### 18. Skeleton

Match the structure and approximate height of the content being loaded. Keep table headers in place and reserve space for rows. For cards, reserve space for the image, title, and metadata. Use a small progress indicator for a local action such as saving.

**Example.** A loading table keeps its headings and displays placeholder rows aligned to its columns.

## Example instruction for an AI assistant

> Apply these component rules to the Opening time and Daily limit fields. Opening time accepts `0830` or `08:30`, shows `08:30`, and uses direct entry without a time menu. Daily limit accepts whole numbers and hides native spin buttons. With Daily limit focused, scroll in both directions over the field and verify that the page moves while the value and focus stay in place.
