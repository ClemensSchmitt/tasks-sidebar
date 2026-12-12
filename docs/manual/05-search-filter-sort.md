# Search, filters, sorting and board interaction semantics

The Task Board applies search, filter and sort locally to the latest task snapshots. These controls do not change the underlying VS Code task definitions or stop/start tasks.

## Search

Try the [sample tasks](../../README.md#quickstart). Search for **web**, then choose **Tags → quality**. Only **Check types** remains. Clear the tag and search text before trying another filter.

The search field performs a case-insensitive substring search across:

- task name;
- provider/source;
- group;
- workspace-folder name;
- tags assigned in tasks.json.

For example, searching `frontend` can match a task whose name does not contain that text if its workspace folder is named `frontend`.

An empty or whitespace-only query matches all tasks.

> Note: search also checks workspace-folder names and task tags, even when those values are not part of the task's display name.

## Filters

### All tasks

Matches all statuses while keeping the search and selected tags in effect.

### Running

Matches snapshots with `isRunning = true`.

This includes lifecycle states represented as live by the board, including:

- Running;
- Stopping;
- Waiting for task end.

### Failed

Matches tasks whose latest outcome is `failed`.

A retry can still appear here while it runs. The filter uses the previous outcome until a new result arrives. The same applies to **Completed** after a successful run.

### Completed

Matches tasks whose latest outcome is `success`.

Cancelled, unknown and stale are not counted as Completed.

### Unknown / stale

Matches when either:

- latest outcome is `unknown`;
- latest outcome is `stale`; or
- progress state is `unknown`.

The third condition is broader than the label may suggest. A task that has never produced a successful duration plan can have unknown progress state and therefore appear in this filter even if it has no terminal Unknown/Stale outcome.

### External providers

Excludes Workspace tasks and Tasks Sidebar global tasks.

This filter does not itself enable external-provider discovery. If `tasksSidebar.includeExternalTasks` is false, external tasks generally are not in the board snapshot to filter.

### Tags

Open **Tags** and check one or more tags. Each checkbox can be toggled by mouse or with Space when focused. A task must contain **every** selected tag (AND), matched case-insensitively. Selecting `tag1` and `tag2` shows tasks with both, including tasks with additional tags; tasks with just one or no tags are excluded. With no tags selected, all tasks are eligible. Use **Clear tags** to remove the tag restriction.

The tag filter is independent of the status filter and combines with search and sorting. It lists distinct tags from all discovered task snapshots, regardless of the current search/status/tag filters. Tags also appear as badges on their task cards.

The list is refreshed with task discovery. A selected tag that disappears from all tasks stays checked and is marked **unavailable**. The board may show zero matches. Uncheck the tag or choose **Clear tags** to remove the restriction.

### Regular expression search

The `.*` button inside the search field enables/disables regex interpretation.
With the button off (default), search is a case-insensitive literal substring.
With it on, the query is a JavaScript regular expression matched case-insensitively
against each task name, provider, group, folder, or tag independently (for
example `^(build|test)`, `lint|format`). The active button remains visibly
selected. A saved view restores both the mode and the query.

Invalid expressions display an inline, screen-reader-accessible message;
the last valid cards remain visible until the expression is fixed or regex
is switched off. Regexes are limited to 256 characters and each searchable
field is examined up to its first 2048 characters to reduce search costs.
Complex expressions may still be slow; avoid nested, unbounded repetitions.
Regex mode combines with existing status/tag filters and sorting.

## Sorting

### Sort: name

Primary ordering is task name, then deterministic tie-breakers.

### Sort: status

Status rank is:

1. live/running;
2. failed;
3. unknown or stale;
4. successful;
5. remaining states such as idle/cancelled.

Within the same rank, deterministic tie-breakers apply.

### Sort: elapsed

Higher elapsed milliseconds sort first.

Idle/completed tasks commonly have zero current elapsed time, so ties then fall back to name/source/id ordering.

### Sort: folder

Workspace-folder name sorts ascending. Tasks without a folder use an empty folder value for comparison, followed by normal tie-breakers.

### Sort: custom (drag)

<img src="../images/order.png" width="410" alt="Custom sort selected (1) and the Move up button on API integration tests (2)">

1. Choose **Sort: custom (drag)**.
2. Focus **↑ Move up** on **API integration tests** and press **Enter** to move it above **Build web client**. Use **↓ Move down** to reverse the move.

You can also drag a card directly. Dragging enables custom sorting automatically. VS Code saves the order in workspace state and leaves `tasks.json` unchanged.

Reordering within a filtered view changes only the positions of visible
logical tasks. Hidden tasks keep their relative slots, so clearing the filter
restores them in those positions. Parallel executions of the same logical
task use its stable ID and move together. New tasks with no saved ID appear
after previously ordered tasks. Removed task IDs remain in the saved order
in case the tasks later return.

Selecting name/status/elapsed/folder does not delete the custom order;
choose **Sort: custom (drag)** again to restore it.

## Deterministic tie handling

After the selected sort key, Tasks Sidebar uses stable comparison fields:

1. task name;
2. source/provider;
3. logical id;
4. concrete execution id.

This is why same-name tasks do not randomly swap positions merely because a periodic refresh occurred.

## Search + filter + sort together

The operations combine as:

```text
latest task snapshots
   ↓
search query
   ↓
selected status or provider filter + all selected tags
   ↓
selected sort + deterministic tie-breakers
   ↓
visible cards
```

Example:

- query: `api`
- filter: Failed
- sort: elapsed

Result: only failed tasks whose searchable fields contain `api`, ordered by descending elapsed value and then stable tie-breakers.

## Parallel executions

Parallel concrete executions can share:

- the same logical task id;
- the same display name/source/folder.

They remain separate snapshots because they have different execution ids.

Search and filters therefore can show more than one card for one logical task when multiple runtime executions are represented.

Tie-breaking by execution id keeps their order deterministic after the other fields match.

## Unknown and stale visibility

Unknown/stale runtime outcomes are intentionally preserved rather than hidden because they represent missing evidence.

Use **Unknown / stale** when investigating:

- missing process-end/exit-code evidence;
- a run that disappeared after reload/reconnect;
- a stop request that was not confirmed;
- a stale execution.

Remember that this filter also includes unknown progress state as described above.

## Empty result sets

There are two distinct empty states.

### Board has no task snapshots

The main empty-state card says the board is ready for its first task and offers:

- Create task;
- Open tasks.json;
- Refresh.

### Tasks exist but current view has no matches

The board shows:

**No matching tasks**

and advises changing search or filters.

This filtered-empty state has `role="status"` so it can be surfaced by assistive technology.

## Saved task views

Set your search, regex mode, status, tags and sort, then choose **Save current view…** from the view selector above search. Give the view a unique name and review its controls before saving. Views set to **Sort: custom (drag)** use the workspace's manual task order.

Select a view to see which tasks match it now. A dot beside the view name marks temporary changes. Use **…** to update a named view, save the changes as a new view or reset the controls. Switching views discards temporary changes. Choose **Manage views…** from the selector to rename or delete a view.

**Default view** clears search, regex and tags, selects **All tasks** and sorts by name. Deleting the selected view returns to Default. The workspace remembers the saved views and the last selected view across window reloads.

## Refresh effects

A backend refresh can change the set/state of task snapshots, but it does not intentionally clear the current in-memory search/filter/sort controls while the same webview context remains alive.

The webview is created with `retainContextWhenHidden: true`, so hiding and showing the view can preserve its in-memory control state.

If the webview is recreated during the same extension session, it restores the temporary controls for the selected view.

Backend refresh results are revision-ordered: an older slow refresh cannot overwrite a newer completed refresh.

## Keyboard interaction

Filter, Tags, and Sort use the same 28 px trigger and option rows, padding, border radius, chevron and anchored menu. VS Code theme colors supply the field, menu, hover, selection and focus states. The workspace picker for **Open tasks.json** and the destination picker for **Create task** use VS Code Quick Pick, including its search and keyboard navigation.

- Use Tab or Shift+Tab to move between controls. Press Enter or Space on a dropdown trigger to open it. Focus moves to a selected option or the first available control.
- Filter and Sort use radio buttons. Arrow keys change the selection and immediately update the board. Click an option or press Enter to close the menu.
- Tags uses checkboxes. Use Tab to move between tags and Space to toggle them. The menu stays open for multiple selections.
- In the view selector and its actions menu, use the arrow keys to move between buttons and Enter or Space to activate one. Escape closes a view dialog and returns focus to the control that opened it.
- Escape closes an open menu and returns focus to its trigger. Moving focus or clicking outside also dismisses the menu.

When a rerender replaces task cards, Tasks Sidebar records the focused action/card identity and attempts to restore focus in this order:

1. same element id;
2. same action + action id;
3. same action on same logical/execution card;
4. same execution card;
5. same logical task card;
6. board container.

If a lifecycle transition removes or disables the prior action, focus falls back rather than becoming lost.

See [Accessibility, keyboard and themes](10-accessibility.md).

## Multi-root example

Imagine:

- folder `project-alpha` contains task `Zeta sort task`;
- folder `project-zeta` contains task `Alpha sort task`.

**Sort: folder** puts the project-alpha task first even though its task name sorts later alphabetically.

**Sort: name** puts Alpha sort task first.

That distinction is part of the manual release smoke fixture.

## Provider example

If external providers are enabled and both are visible:

```text
Workspace · build
npm       · build
```

Searching `npm` matches the provider field even though both task names are `build`.

The External providers filter keeps the npm card and excludes the Workspace card.

## View state is presentation only

Changing query/filter/sort:

- does not modify `tasks.json`;
- does not change which tasks VS Code provides;
- does not terminate hidden running tasks;
- does not remove history;
- does not change external-provider configuration.

A running task hidden by a filter remains running.

## Related chapters

- [Discovery and providers](02-discovery-providers-identities.md)
- [Execution lifecycle](03-execution-lifecycle.md)
- [Accessibility](10-accessibility.md)
- [Troubleshooting](09-troubleshooting.md)
