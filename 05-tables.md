# Tables

A Table is the workspace for one repeatable batch or evaluation workflow. It keeps example data, generated results, checks, and review tools together. A Table contains one or more sheets. Each sheet has its own rows, columns, values, runs, scorecard, history, and analytics.

**Support router › Ticket checks**

| Ticket | Expected route | Router v1 | Router v2 |
| --- | --- | --- | --- |
| I was charged twice. | billing | billing | billing |
| The app crashes on startup. | technical | technical | technical |
| My invoice lists an extra seat. | billing | **technical** | billing |

Highlight the mismatch in the last row. Selecting it opens the exact input, output and expected value.

Here the **row** is one ticket example. A **column** describes one input or result for every row. A **cell** is the value at one row-column intersection. Text cells are editable. Computed cells are produced by running their column’s configured work.

## Create and populate a Table

1. Start a Table with a prompt, import request history, or start blank. A fresh Table has a sheet and starter text column. Rename the Table and sheet to fit the workflow, such as “Support router” and “Ticket checks.”
2. Add rows manually for a small test set. Use Upload to bring in a CSV or choose request history to select logged requests. Each selected request becomes a row. Download the current sheet when you need an export for review or offline analysis.
3. Use text columns for source inputs, expected labels, notes, and other values you supply. For the router, add `Ticket` and `Expected route`. Enter representative billing and technical examples.
4. Add a computed column for the prompt or workflow that classifies each ticket. Map its input variable to `Ticket`. Add a check column that compares the result with `Expected route`.
5. Run the sheet or a narrower selection, then inspect the computed cells and failures. Save a meaningful version checkpoint before a large prompt or data change.

## Imports and source mapping

CSV import is a way to create sheet rows from existing tabular data. Request-history import lets a person select logged requests and add them to a sheet. When imported requests contain values used by the prompt, map each prompt input to the corresponding source column. If a variable has no mapping, it cannot receive the intended row value. A mapping is a dependency, so changes to its source can make downstream computed results stale.

Keep expected answers in a separate text column. This makes it possible to inspect the example and check result side by side. Use multiple sheets for related groups that need distinct rows or columns, such as a main ticket set and an edge-case set.

## Versions and exports

Use **History** to save and review sheet checkpoints. Save before importing a new sample, changing the router prompt, remapping inputs, or rerunning a broad set. Version history can show previews and differences, and supports restoring an older state. Check the preview before restore because it changes the current working state. Use **Download** for a snapshot of the current sheet. An export is useful for review, but it does not replace the live sheet’s run state or scorecard.

## Grid behavior

Show sheet tabs, a row selector, column headers with actions, and a toolbar with Run, Stop, Scorecard, History and Analytics. The grid should support paste, search, filtering and resizing. Click a computed cell to inspect the complete result, run state and error. Protect mapped columns from accidental deletion by listing the affected steps first.

For shared cases across sheets, optionally add a **Composition** column. It mirrors an existing column by row position without running a model. Show the source sheet and column, flag missing positions and make dependent results stale when the source changes. Reject circular references.

## Acceptance checks

1. Create “Support router” with one sheet and add a ticket row containing an expected route.
2. Add a computed router column and verify its prompt input is mapped to `Ticket`.
3. Change the ticket text and verify the prior computed result is marked stale before it is trusted again.
4. Import CSV rows and confirm headers and values are available as text columns. Select request-history items and confirm each selected item becomes a row.
5. Add a second sheet and verify its rows and columns can differ from the first sheet.
6. Save a version, edit a value, inspect the before-and-after view, and restore the saved version.
7. Download the current sheet and verify it contains the visible sheet data.

Continue to [Evaluations in Tables](06-evaluations-in-tables.md) for execution and scoring. A [workflow](07-agent-workflows.md) can also supply a computed column.

[Database example for this feature](13-data-models.md#table-dependencies)

---

[Guide home](README.md) · Previous — [Release labels](04-release-labels.md) · Next — [Evaluations in Tables](06-evaluations-in-tables.md)
