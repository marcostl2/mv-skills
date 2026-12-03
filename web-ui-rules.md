# Web UI Rules

Follow these instructions when building, editing, or reviewing a web interface. Preserve existing flows outside the scope of the task. Use the project's components and design tokens where they meet these rules. If a behavior needs to change in several places, start with the shared component or style. Apply the same standards to native controls, custom components, and components supplied by a library.

## Controls and interaction

1. **Use the hand cursor for available actions.** Apply `cursor: pointer` across the full hit area of buttons, links, select controls, menu items, tabs, and clickable checkbox and radio labels. Use the text cursor where people can type or select text. Use a non-pointer cursor for disabled controls and block activation by mouse, touch, and keyboard. Use buttons to perform actions and links to navigate.
2. **Give hover feedback while keeping the layout stable.** Change the background, border, or contrast subtly. Keep control dimensions, text, icons, and neighboring elements in place. A clickable table row can gain a subtle background. A card can change its border color while its title and arrow stay in place. Make essential actions and information available through keyboard and touch as well.
3. **Distinguish hover, focus, selection, and error.** Show which option is under the pointer, which is active during keyboard navigation, and which value is confirmed. Keep keyboard focus visible on selected items and retain the error indication when an invalid field receives focus. Pair color with text, an icon, or another cue that conveys the state. Keep the entire focus outline visible.
4. **Use consistent selection controls throughout the product.** Prefer a native select when it serves the task. When you need a custom select, reuse an accessible component with a consistent trigger, options, and selection indicator. Arrow keys move the active option, Enter confirms it, and Escape closes the menu without changing the value. Keep the menu within the viewport. Use tabs to switch panels and segmented controls to choose a value or mode.
5. **Coordinate motion, focus, and dismissal.** Use short enter and exit transitions for custom menus and panels that can reverse on rapid clicks. With `prefers-reduced-motion`, switch states immediately or retain only motion essential to the task. On close, return focus to the trigger or the logical point where the user resumes. Support Escape and outside clicks to dismiss contextual menus. Give people a clear way to save, cancel, or discard pending edits in a panel.

## Layout and consistency

6. **Align related controls and size their hit areas.** Use the same height scale for buttons, inputs, and selects in a toolbar. Align card actions across a row even when titles vary in length. Aim for a 44 × 44 CSS pixel hit area on touch screens, especially for icon-only buttons. The icon itself can be smaller than the hit area.
7. **Keep related content close together.** Place labels near their fields, descriptions near their headings, and metadata near the item it describes. Use more space between groups. On narrow screens, rearrange groups while preserving reading order and keeping actions near the content they affect. Check long text, wrapping, and zoom.
8. **Use tokens that describe their purpose.** Controls in the same family share backgrounds, borders, and states. Give neutral borders, focus, selection, and error distinct roles. Check contrast against the actual surface where each state appears. Reserve the strongest visual emphasis for the action that moves the task forward. Use the product's own colors, radii, shadows, and durations.
9. **Reuse components for the same purpose.** Use the same status component in a table and in a detail view. Give applied filters and removable field values consistent treatments. Inline alerts and transient confirmations can share a visual foundation while keeping their respective behaviors.
10. **Use a consistent set of functional icons.** Use the same symbol for the same action. Give icon-only buttons accessible names. Where a tooltip helps explain an action, show it on hover and keyboard focus, and keep the action usable on touch screens.

## States, messages, and recovery

11. **Show what happens during and after an action.** During submission, keep the button's dimensions stable, use a progress label such as `Saving`, and keep any indicator in a consistent position. Block duplicate submissions while the operation is pending and confirm success after it completes. Give feedback on the control itself when that is enough, such as `Copied`. Announce important results to screen readers.
12. **Respond to each list state.** While loading, use a skeleton that resembles the final content when it helps keep the layout stable. On first use, offer to create the first item when possible. For a search with no matches, keep the query and filters visible and offer a way to adjust them. On failure, preserve context and offer a retry when it can help. When a queue is complete, confirm that everything is up to date.
13. **Show information that helps people proceed.** For an attachment, show upload progress and explain what to do if it fails. If the name and size already communicate that the file is available, show those two details. Use badges, icons, or status text when they clarify the situation.
14. **Name the outcome in the action and explain the fix in an error.** Use `Approve request` for the action and `Request approved` for the confirmation. Keep field labels visible and associate messages with their fields. If validation blocks submission, identify the field and explain how to fix it, preserve other answers, and move focus to the first relevant error.

## Search, tables, and editing

15. **Give sortable columns a third state.** Cycle through ascending, descending, and unsorted. When clearing the sort, return to the list's default order and preserve filters and selection. Communicate the current sort direction visually and to screen readers.
16. **Treat edits as a draft when filters have an Apply action.** The list, result count, and active filter indicators reflect the applied criteria. Cancel restores the last confirmed settings. Removing an applied filter changes only that criterion. Make it clear whether clearing filters affects the draft or the results as well.
17. **Format values without disrupting editing.** Use the appropriate field type and keyboard. Support pasting, deleting, selecting, and editing in the middle of a value. Keep the caret in the expected position when applying masks, prefixes, or highlights. Validate when the message can help, such as when the user leaves the field or submits the form, and give them time to finish typing.

## How to use these rules with an AI assistant

Include this file in the task context and specify where the rules apply.

> Follow `web-ui-rules.md` when adding filters to the requests list. Reuse the project's fields, buttons, and tokens. Let people search by title and filter by status. Update the list when they apply the filters, and provide a `Clear filters` action that restores the full list. Explain what they can do when there are no matches. Verify the flow with a mouse, keyboard, and touch.

Before finishing, review the states the flow uses. Check cursor behavior across each hit area, hover and focus states, keyboard activation and dismissal, touch, zoom, long content, and reduced motion. Confirm that applying, canceling, or clearing produces the expected change and that users can resume their work.

## Example in a single HTML file

Save the block below as `filters.html` and open it in a browser. Type `profile` or select a status. The list updates when you choose **Apply filters** or press Enter in the search field. Combine a query and a status that have no matches to see the empty state. **Clear filters** restores the full list and returns focus to search. When adapting this example to a framework, use the project's components and state management to keep the same behavior.

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Requests</title>
  <style>
    :root {
      color-scheme: light dark;
      --surface: Canvas;
      --text: CanvasText;
      --border: GrayText;
      --focus: Highlight;
      --control-height: 44px;
      --radius: 0.5rem;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      background: var(--surface);
      color: var(--text);
      font: 1rem / 1.5 system-ui, sans-serif;
    }

    main {
      max-inline-size: 48rem;
      margin-inline: auto;
      padding: clamp(1rem, 4vw, 2rem);
    }

    form {
      display: flex;
      flex-wrap: wrap;
      align-items: end;
      gap: 1rem;
    }

    label { display: grid; gap: 0.25rem; flex: 1 1 12rem; min-inline-size: 0; }

    input, select, button {
      min-block-size: var(--control-height);
      max-inline-size: 100%;
      padding: 0.5rem 0.75rem;
      border: 1px solid var(--border);
      border-radius: var(--radius);
      background: var(--surface);
      color: var(--text);
      font: inherit;
    }

    input, select { inline-size: 100%; min-inline-size: 0; }
    input { cursor: text; }
    :is(select, button):enabled { cursor: pointer; }
    :is(input, select, button):disabled { cursor: default; color: GrayText; }
    button[type="submit"] { background: var(--text); color: var(--surface); }
    :is(input, select, button):focus-visible { outline: 2px solid var(--focus); outline-offset: 2px; }

    @media (hover: hover) {
      :is(input, select, button):enabled:hover { border-color: var(--focus); }
    }
  </style>
</head>
<body>
  <main>
    <h1>Requests</h1>

    <form id="filters">
      <label>
        Search by title
        <input id="query" type="search">
      </label>
      <label>
        Status
        <select id="status">
          <option value="">All</option>
          <option value="open">Open</option>
          <option value="done">Completed</option>
        </select>
      </label>
      <button type="submit">Apply filters</button>
      <button id="clear" type="button" disabled>Clear filters</button>
    </form>

    <p id="summary" role="status">3 requests.</p>
    <ul id="results">
      <li data-status="open"><span data-title>Update profile</span> — Open</li>
      <li data-status="done"><span data-title>Review permissions</span> — Completed</li>
      <li data-status="open"><span data-title>Add a location</span> — Open</li>
    </ul>
  </main>

  <script>
    const form = document.querySelector("#filters");
    const query = document.querySelector("#query");
    const status = document.querySelector("#status");
    const clear = document.querySelector("#clear");
    const summary = document.querySelector("#summary");
    const results = document.querySelector("#results");
    const items = Array.from(results.children);
    let applied = { query: "", status: "" };

    function syncClearButton() {
      clear.disabled = !(
        query.value || status.value || applied.query || applied.status
      );
    }

    function render() {
      const term = applied.query.toLocaleLowerCase("en");
      let count = 0;

      for (const item of items) {
        const title = item.querySelector("[data-title]").textContent;
        const matchesQuery = title.toLocaleLowerCase("en").includes(term);
        const matchesStatus = !applied.status || item.dataset.status === applied.status;
        item.hidden = !(matchesQuery && matchesStatus);
        if (!item.hidden) count += 1;
      }

      results.hidden = count === 0;
      const total = count === 1 ? "1 request." : `${count} requests.`;
      const message = count ? total : "No matching requests. Adjust or clear the filters.";
      const statusOption = Array.from(status.options).find((option) => option.value === applied.status);
      const criteria = [
        applied.query && `title contains “${applied.query}”`,
        applied.status && statusOption.textContent,
      ].filter(Boolean).join(" · ");

      summary.textContent = criteria ? `${message} Applied filters — ${criteria}.` : message;
      syncClearButton();
    }

    form.addEventListener("input", syncClearButton);
    form.addEventListener("change", syncClearButton);

    form.addEventListener("submit", (event) => {
      event.preventDefault();
      applied = { query: query.value.trim(), status: status.value };
      render();
    });

    clear.addEventListener("click", () => {
      form.reset();
      applied = { query: "", status: "" };
      render();
      query.focus();
    });
  </script>
</body>
</html>
```
