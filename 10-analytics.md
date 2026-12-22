# Analytics

Analytics summarizes requests and traces over a selected time range. Provide separate request and trace views with a shared filter context, timezone selector, and URL-synced query state. The page header should identify the selected view and date range. Charts and KPI cards should show request volume, latency, token usage, status distribution, and prompt or model breakdowns where data is available. Empty states should distinguish no activity from a filter with no matches.

Use the “Support router” example to compare request activity for v1 production and v2 candidate. Applying a prompt-version filter should update charts and the associated records table together. Clicking a chart segment or selecting a time bucket should refine the record filters and expose the matching logs or traces. Make the applied filter visible and easy to clear. A link from a chart selection to records should preserve its date range, timezone, and prompt/version constraints.

## How PromptLayer uses OpenSearch

PromptLayer sends work to a background processor that builds search documents in batches. The request streams (`requests-*`) hold one document per logged call. The [trace streams](09-traces.md#one-trace-document) group an execution’s spans into one document. A small installation can start with SQL queries over the [same records](13-data-models.md#requests-and-spans) and add OpenSearch when search or aggregation becomes slow.

Here is a shortened request document for the invoice example. Values are synthetic. `pl_id` links to the original request, `engine` identifies the model and `prompt_version_number` records the version that ran.

```json
{
  "@timestamp": "2026-06-01T10:15:00.000Z",
  "workspace_id": "7", "pl_id": "501",
  "prompt_id": "42", "prompt_version_number": 2,
  "trace_id": "a12b34cd567890efa12b34cd567890ef",
  "provider_type": "example", "engine": "router-demo",
  "request_start_time": "2026-06-01T10:15:00.000Z",
  "request_end_time": "2026-06-01T10:15:00.420Z",
  "status": "SUCCESS", "latency_ms": 420,
  "input_tokens": 38, "output_tokens": 1, "cost": 0.0002,
  "tags": ["demo"], "output_text": "billing",
  "input_variables": [
    {"key": "ticket", "value": null, "value_text": "My invoice lists an extra seat."}
  ],
  "metadata": [
    {"key": "source", "value": "workflow", "value_text": null}
  ]
}
```

Map IDs, model names, status and tags as `keyword` for exact filters. Use dates for time, numeric fields for counts and latency, and `scaled_float` for cost. Map `metadata` and `input_variables` as `nested`. Match a key and its value within the same entry so a filter for `source = workflow` cannot accidentally match `source = playground` alongside `category = workflow`. Keep short values in `value` and searchable prose in `value_text`. Omit content fields when only metrics are needed.

## From a chart to its requests

For one day of activity, ask OpenSearch for aggregates using `size: 0`. This example queries the demo calls for Support router v2, grouped by hour in UTC.

```json
{
  "size": 0,
  "query": {"bool": {"filter": [
    {"term": {"workspace_id": "7"}},
    {"term": {"prompt_id": "42"}},
    {"term": {"prompt_version_number": 2}},
    {"term": {"tags": "demo"}},
    {"range": {"request_start_time": {"gte": "2026-06-01T00:00:00Z", "lt": "2026-06-02T00:00:00Z"}}}
  ]}},
  "aggs": {"hours": {
    "date_histogram": {"field": "request_start_time", "fixed_interval": "1h", "time_zone": "UTC"},
    "aggs": {"cost_usd": {"sum": {"field": "cost"}}, "priced": {"value_count": {"field": "cost"}}}
  }}
}
```

Use each bucket’s `doc_count` for volume and `priced` for cost coverage. With only the document above, the 10 AM bucket has one call costing $0.0002. On click, reuse the filters, narrow the interval to 10 AM inclusive through 11 AM exclusive and fetch a page of hits. Apply workspace and retention rules to both queries. For a latency chart, use `percentiles` over `latency_ms` on completed requests.

## Counting rules

- Count each distinct model request once, including failed calls. Streaming chunks belong to the same call. A retry that makes a new call is a separate request.
- Count one trace per execution. A workflow that calls two models produces one trace and two requests. Opening the trace should reveal both calls. Sum usage from the calls once, even when the parent span carries a total.
- Calculate error rate as failed calls divided by completed and failed calls combined. Show canceled and running calls separately. Report median and p95 latency for completed calls with timing data. Use elapsed time for workflow duration.
- Sum known token counts and estimated costs. Show how many requests supplied the measurements. Display unavailable when none did.
- Offer a source filter for application traffic, Playground, Table runs and test data. Keep demo traffic out of production totals by default. Use the version recorded at execution time even after a label moves.

## Investigate a change

If the error rate rises after a release, select the affected time bucket, group by recorded version and open the failed requests. Preserve the time filter when following one of those requests to a trace. To make a regression test, add the failed input to a Table and enter the expected answer. The sheet’s scorecard measures correctness separately from whether a call completed.

## Acceptance checks

- Choosing a date range and filtering to Support router v2 refreshes KPI cards and charts with the same query context.
- Clicking a time bucket opens the matching requests. Two calls in one completed workflow count as two requests and one trace.
- Clearing one filter preserves the remaining filters and selected timezone.
- With three completed calls, one failed call and one cancellation, the error rate is 25%.
- When only one of two calls has token data, the total shows coverage of one of two calls.

See [request logs](08-request-logs.md) and [traces](09-traces.md) for filtered records, [playground](03-playground.md) for running versions, and [README](README.md) for the product overview.

---

[Guide home](README.md) · Previous — [Traces](09-traces.md) · Next — [Import and export](11-import-export.md)
