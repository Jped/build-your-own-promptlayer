# Traces

The traces area provides a searchable list of grouped executions and a detail view for one trace. Give the list filters for time, workflow, status, and trace attributes, plus a date range. Selecting a row opens a trace detail view without losing the search context. The detail view shows a summary and a hierarchical span list alongside a time waterfall. The trace’s root and child spans should be visually distinct, with status, duration, and errors visible at a glance.

## Follow a run

For the first implementation, give a run one trace ID. Link each child span to its parent and use a common time origin for all bars. Render siblings on separate lines when they overlap. The root duration measures elapsed time. Summing child durations will double-count parallel work. Attach late arrivals to the correct parent and mark missing parents explicitly.

Use “Support router” as the synthetic example. A trace can show a workflow invocation using v2 candidate, the `ticket` input, a prompt span, and a final `billing` or `technical` response. Selecting a span opens a detail panel with input/output, attributes, events, exception information, and linked request-log metadata when present. Clicking an associated request log opens the matching log detail. Clicking a workflow entity opens its workflow page or version detail so the operator can inspect the exact configuration.

Support timeline zoom and range selection while keeping span rows aligned to the same time scale. Selecting a span should focus its details without changing the overall trace. For long traces, keep hierarchy navigation available while scrolling the waterfall. Show a clear empty or unavailable state when spans cannot be loaded. Trace summaries may include total duration, status, input, final output, and linked entities. Use span-level data to derive summary fields when a root span does not own a request log.

## One trace document

PromptLayer indexes a trace summary and its nested `spans` in `traces_*`. This shortened example matches the [request document](10-analytics.md#how-promptlayer-uses-opensearch) for the invoice ticket. The workflow took 500 ms, including a 420 ms model call. The cost belongs to that call and rolls up once.

```json
{
  "workspace_id": 7, "trace_id": "a12b34cd567890efa12b34cd567890ef",
  "trace_start": "2026-06-01T10:14:59.960Z",
  "trace_end": "2026-06-01T10:15:00.460Z",
  "trace_duration_ms": 500, "trace_status": "success",
  "trace_span_count": 2, "trace_total_cost_usd": 0.0002,
  "spans": [
    {"span_id": "0000000000000001", "parent_span_id": null,
     "name": "Route ticket", "duration_ms": 500},
    {"span_id": "0000000000000002", "parent_span_id": "0000000000000001",
     "name": "Support router", "prompt_id": "42", "prompt_version_number": 2,
     "duration_ms": 420, "cost_usd": 0.0002}
  ]
}
```

Use the root fields for the list view. For “traces where Support router v2 ran,” match prompt ID and version inside one nested span. Use [the underlying span records](13-data-models.md#requests-and-spans) for timing and detail. When more spans arrive, refresh the document identified by `workspace_id:trace_id`. Keep unfinished duration and cost totals pending.

## Reuse a trace

**Add to Table** opens a sheet chooser and previews the workflow input and final answer. Start with one row per trace. Keep the trace link so users can investigate a misrouted ticket without copying all the spans. Preserve trace context if the user returns from a linked log or workflow. Filters should be URL-backed so refreshing or sharing a search preserves its scope.

## Acceptance checks

- Searching for a workflow and selecting a trace opens its span hierarchy and aligned waterfall.
- Selecting the prompt span shows the `ticket` input and response or an explicit loading/error state.
- Selecting a linked request log opens that record, and returning keeps the trace selected.
- Clicking the workflow entity opens the correct workflow/version page.
- Adding a trace to a Table confirms the destination and reports the operation outcome.

See [agent workflows](07-agent-workflows.md) for workflow inspection, [request logs](08-request-logs.md) for individual calls, and [tables](05-tables.md) to reuse traces as test cases.

---

[Guide home](README.md) · Previous — [Request logs](08-request-logs.md) · Next — [Analytics](10-analytics.md)
