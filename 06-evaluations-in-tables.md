# Evaluations in Tables

Evaluate a prompt or agent directly in the sheet that holds its test cases. A prompt or workflow column produces an output for each row. Other computed columns can check, transform, compare, or grade that output. A scorecard summarizes defined criteria and keeps row-level results and evidence available for review.

Use the “Support router” Table from [Tables](05-tables.md). Each ticket row has a ticket, an expected route (`billing` or `technical`), and a computed router result. A comparison evaluator can check whether the result matches the expected route. A scorecard can summarize classification accuracy and show which tickets failed.

## Build the evaluation flow

1. Create the input and expected-label text columns. Keep the expected label separate from the model output so the check has a trusted reference.
2. Add a prompt or workflow column for the router and map its input to `Ticket`. Then add a computed check or evaluator column that reads the result and expected label.
3. Make dependencies explicit. A computed column reads mapped source columns. When a source value, mapping, configuration, or upstream output changes, dependent computed cells may become stale. A stale result can still be visible, but should not be treated as current until rerun.
4. Run at the smallest useful scope. Run a selected cell to debug one ticket, a row after changing one example, a column after changing its configuration, or stale cells after upstream changes. A sheet-wide run is useful after a broad import or a large configuration update. Dependencies may require upstream work to execute before downstream cells.
5. Inspect results and errors. Computed cells move through queued, dispatched, running, completed, failed, and stale states. A failed cell should expose enough error or execution detail to diagnose it. Fix the source or configuration, then rerun the failed or stale scope.
6. Cancel queued, dispatched, or running work if the operation should stop. Cancellation is scoped to active work. After correction, start another run for the affected cells. Do not expect cancellation to undo completed outputs.

## Scorecard panel

Click the sheet's score badge to open **Scorecard**. Show the aggregate, verdict, coverage, time of last calculation and an **Add evaluator** action. A cell produces an answer. A scorecard says how well that answer meets the criteria.

- **Row evaluator.** Pick an output and a check such as Compare Values, Contains Text, Regex Match or Valid Format. Allow either a fixed target or a reference column. Show expected and actual values side by side.
- **AI Judge.** For subjective output, let the user select a model, write a rubric, map inputs and choose a pass threshold. Show the verdict and explanation for each row. If the judge fails to run or returns an invalid grade, surface an error and allow retry. Keep it separate from a failing answer.
- **Column evaluator.** Compute a metric across the sheet. For classification, compare predicted and expected labels ignoring case and surrounding whitespace. Show accuracy, misclassified rows and, optionally, precision, recall, F1 and a confusion matrix. Use numeric summaries such as p95 latency for information only.

Start with accuracy and a pass threshold. Show **2 of 3 correct** for the baseline in the [walkthrough](README.md). Calculate accuracy over rows with a valid prediction and expected label. Show coverage separately. If just two of three rows ran and both passed, display **2 of 2 correct, 2 of 3 evaluated** and keep the verdict incomplete. Exclude missing, failed or stale runs until they have a current result. With multiple criteria, allow weights and required checks. In a weighted average a weight of two counts twice as much as one. A required failure can block a passing verdict even when the average is high.

## Compare versions

Put the two prompt versions in separate columns using the same input rows. Resolve each version once for the batch. Open **Failed** to inspect mismatches and highlight rows that passed previously but now fail. Keep model and check settings visible. To test an agent, add a [Workflow column](07-agent-workflows.md), select its queue output and apply the same checks.

After an edit, mark old scores out of date and offer recalculation. Changing only the grading rule should reuse completed model responses. Ignore late results for superseded inputs. Save sheet checkpoints for comparisons over time. Open sheet Analytics to review calls for that sheet.

## Acceptance checks

1. Run Support router on one billing and one technical row and verify each output cell has an observable run status.
2. Change one ticket and verify dependent computed cells become stale. Rerun only that row and verify downstream checks refresh.
3. Change the router prompt and run the router column. Confirm checks that depend on the output are refreshed after their source completes.
4. Cancel an active run and confirm queued or running work stops where possible. Start a corrected run and verify it can complete.
5. Configure classification evaluation against `Expected route`. Confirm aggregate metrics and per-row pass/fail identify a deliberately misclassified ticket.
6. Change an evaluator setting and confirm the prior score is indicated as out of date until recalculation.
7. Inspect a failed row’s criterion and evidence, then compare a saved version and its score history.
8. Open analytics from the sheet and confirm its requests are scoped to this Table and sheet.

See [Agent workflows](07-agent-workflows.md) for workflow execution and the [README](README.md) for navigation.

[Database example for this feature](13-data-models.md#scorecards-and-evidence)

---

[Guide home](README.md) · Previous — [Tables](05-tables.md) · Next — [Agent workflow builder](07-agent-workflows.md)
