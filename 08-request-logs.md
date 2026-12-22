# Request logs

Request logs are a searchable, paged record of prompt calls. Show a structured filter bar above a grid. Useful columns include time, prompt and version, status, input preview, response preview, latency, token counts, score, and tags when available. Users can combine filters for prompt, version, time range, status, and input variables. Keep filters reflected in the URL so a copied link reopens the same result set. Changing a filter resets paging to the first page.

## Inspect and replay

Use the running “Support router” example. The logs can include calls to v1 production and v2 candidate, each with the `ticket` input and a `billing` or `technical` result. Clicking a row opens a detail panel with the full input, output, model, timing, and status. If the call belongs to a playground session, provide a link to reopen that run in Playground. Make the prompt/version link lead to the relevant version detail.

Use **Replay** to open the recorded version and original inputs in Playground. A new run gets its own request and retains a link to its source. If inputs were omitted, ask for them. A moved release label must never silently change a replay.

## Turn a call into a test

Show selection actions only when rows are selected. Let users add selected request records to a Table sheet, with a dialog to select the sheet, map the input fields and review the row count. Keep the prior output as an observed answer. The user supplies the expected answer. Show the queued/completed outcome and keep selection if the operation fails. A single row can also be added from its detail view. Respect the active filters when offering bulk selection, and make it clear whether selection covers visible rows or all matching rows.

Previews can load after the first page appears. Show a pending state in those cells and update them when available. Keep the grid usable while previews load. Empty results should invite filter adjustment. A request that has expired or is unavailable should show a concise explanation instead of a blank detail panel. Retain date range and timezone context when moving between records.

## Acceptance checks

- Filtering by Support router v2 and status returns only matching calls, and the URL reflects active filters.
- Opening a row with captured content shows its `ticket`, response, version, and latency.
- A playground-origin record links to the corresponding session and version.
- Selecting two rows and adding them to a table confirms the destination and reports success or failure.
- Changing filters returns paging to the first result page.

Use the [playground](03-playground.md) to rerun a selected call and [tables](05-tables.md) to inspect imported records. See [analytics](10-analytics.md) for aggregate views.

[Database example for this feature](13-data-models.md#requests-and-spans)

---

[Guide home](README.md) · Previous — [Agent workflow builder](07-agent-workflows.md) · Next — [Traces](09-traces.md)
