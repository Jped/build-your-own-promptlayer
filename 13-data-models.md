# Database examples

Use these sketches when implementing the linked features. They use selected fields from PromptLayer’s PostgreSQL models and synthetic IDs. Each line names a table and the columns that matter for the example. Add ordinary primary keys and foreign keys in your own migrations. Store flexible templates, column settings and step results as JSON. Give relationships you need to follow or validate their own columns.

## Prompt versions and labels

```text
prompt_registry  (id, workspace_id, prompt_name, is_snippet)
prompt_versions  (id, prompt_id, number, prompt_template, parent_version_id, archived)
prompt_labels    (prompt_id, name, prompt_version_id)
```

| Prompt ID | Version row ID | Version number | Assigned label |
| --- | --- | --- | --- |
| 42 | 101 | 1 | production |
| 42 | 102 | 2 | candidate |

[Promote v2](04-release-labels.md) by changing the `production` label’s target from `101` to `102` in one transaction. Verify the target belongs to prompt 42. Keep one row per prompt and label name and one version per prompt and number. Requests record the public number `2`, while the label references row `102`. Rolling back leaves prior requests intact.

## Table dependencies

```text
smart_tables               (id, workspace_id, title)
smart_sheets               (id, smart_table_id, title, row_count)
smart_columns              (id, sheet_id, title, type, config, config_hash)
smart_column_dependencies  (smart_column_id, dependency_smart_column_id, config_key)
smart_cells                (sheet_id, smart_column_id, row_index, value, status, input_hash, execution_id)
smart_sheet_versions       (sheet_id, version_number, snapshot)
```

In [Ticket checks](05-tables.md), column A contains the ticket, B the expected route, C the v1 result and D the v2 result. Store the dependencies `C → A` and `D → A` using stable column IDs. Each arrow means “reads from.” Renaming A should leave both mappings intact.

- **Edit the invoice in A.** Mark C and D stale on that row. Let a worker write a new result only if the execution ID and inputs still match.
- **Correct the expected route in B.** Recalculate dependent grades. Neither router needs to run again.
- **Restore a checkpoint.** Keep the cells and their column definitions together. Scope each row index to the saved sheet revision so later sorting or insertion cannot change the meaning of an old result.

## Scorecards and evidence

```text
scorecards              (id, sheet_id, aggregation, config_hash, latest_calculation_id)
scorecard_steps         (id, scorecard_id, primitive_type, target_column_id, source_column_ids, weight, required)
scorecard_calculations  (id, scorecard_id, sheet_revision, config_hash, status, aggregate_score)
scorecard_row_results   (calculation_id, row_index, aggregate_verdict, step_results, input_hash)
```

For the [v1 accuracy check](06-evaluations-in-tables.md), compare C against B. Save the calculation with its sheet revision and grading configuration fingerprint. Clicking **2 of 3 correct** should load that calculation’s row results. The invoice row should show expected `billing` and actual `technical` even after a later run fixes the mistake. Keep the expected and actual values in the evidence or point to an immutable snapshot. Advance the latest result only while the revision and configuration still match.

## Workflow definitions and runs

```text
workflows                    (id, workspace_id, name)
workflow_versions            (id, workflow_id, number, required_input_variables)
workflow_nodes               (id, workflow_version_id, name, node_type, configuration, dependencies)
workflow_version_executions  (id, workflow_version_id, input_variables, trace_id)
workflow_node_outputs        (workflow_version_execution_id, workflow_node_id, status, value, error_message)
```

In [Route ticket](07-agent-workflows.md), the published nodes hold the routing rules and input mappings. Each invocation gets a separate execution. Keep one current output per execution and node. The invoice run can show Billing completed and Tech skipped. Publishing new rules tomorrow should leave this run attached to its original graph. If you need every retry, keep attempts in a separate history.

## Requests and spans

```text
request_logs_v2  (id, workspace_id, prompt_id, prompt_version_number, span_id, request_start_time,
                  request_end_time, engine, status, input_tokens, output_tokens, price)
spans            (workspace_id, trace_id, span_id, parent_id, name, start, end, attributes)
```

Follow request `501` in workspace `7` to span `0000000000000002` using `span_id`. Its `parent_id` points to the workflow span. Its `trace_id` opens the [whole trace](09-traces.md#one-trace-document). Allow requests without a span to appear in [Request logs](08-request-logs.md).

For the [OpenSearch request document](10-analytics.md#how-promptlayer-uses-opensearch), turn `id` into `pl_id`, copy `price` to `cost`, derive milliseconds from the timestamps and get `trace_id` from the matching span. In the trace document, `parent_id` becomes `parent_span_id`. Index request lookups by workspace and start time, and span lookups by workspace and trace ID. If indexing runs twice for the same record, verify the chart still counts it once.

---

[Guide home](README.md) · Previous — [API reference](12-api-reference.md)
