# Agent workflow builder

A visual workflow builder assembles an agent as a directed graph. Nodes perform steps, and wires determine what runs next. Users configure, validate, test, inspect, and version workflows without code.

## Editor layout and mapping

Use a canvas for the graph, a node palette for adding steps, and a contextual inspector for editing the selected node. Show each node’s name, type, and run state. The inspector exposes node-specific settings and inline errors. Include zoom, fit-to-screen, undo, and redo.

Represent each step’s result as named outputs. Let users map an input from a workflow input, an earlier node output, or a literal value where appropriate. Show the selected source and output name. Reject missing sources and refresh mappings when a node changes.

## Core nodes

| Node | Purpose | Typical setup |
| --- | --- | --- |
| Input | Declares values supplied when a run starts | Name, value type, required status |
| Prompt or agent | Sends mapped context to a model and returns a response | Prompt, model, expected output shape, optional tools |
| Condition | Chooses a path using an output value and an operator | Source, comparison, true and false paths |
| Transform | Extracts, combines, or formats values | Source mappings and a small operation |
| Tool | Invokes one explicitly configured action | Tool choice and mapped arguments |
| Output | Publishes the final result of the workflow | Output name and source mapping |

Treat a model call with tools as an agent step. The model may request a tool, the workflow executes it, and the result returns to the agent. Show calls and results as child events. Cap tool calls and surface malformed or unavailable requests as errors.

## Branches, joins, and loops

Let users click a connection to define when that path runs. Pick an upstream value, optionally select a field in a structured result, choose a comparison and enter a literal or mapped value. Support equality, numeric comparisons, membership and missing values. Combine checks with **All** or **Any**. Make every condition visible on its wire.

For a first release, use mutually exclusive branches. Schedule a step only when its required inputs are ready and the incoming condition is true. Mark the unused branch skipped. A join should accept the chosen branch’s result without waiting on the skipped one. Show an error if no branch produces a required output or multiple branches compete for the same result.

Defer loops until ordinary graphs are reliable. Prefer a bounded repeat over a list. If a while loop is included, require a stop condition and a positive maximum iteration count. Stop at the configured bound and show which iteration ended or failed. Set a global step budget as a safeguard.

## Validation and testing

Validate while editing and before run or publish. Check for disconnected required inputs, missing node configuration, invalid mappings, unreachable outputs, cycles outside supported loop nodes, and branches that fail to provide a usable result. Show errors on nodes and in a summary banner. Disable a run that cannot start safely and explain the blocking issue.

Offer a test-run dialog that asks for workflow input values and streams progress. Mark nodes queued, running, completed, skipped, or failed. Show the final result, duration, and per-node inputs and outputs, with direct access to failed nodes.

Expose a **Test step** action. Let the user supply sample inputs or reuse a successful upstream result. Display the mapped values before running. A retry should never silently repeat a completed external action. Use a mock tool for the first walkthrough.

## Run, version, and trace

Keep a draft editable and save meaningful changes as numbered versions. Identify the version each test run executed. Publishing should pin a chosen version to a release label, while later edits create a new draft so a running release remains reproducible. This follows the release-label model described in [release labels](04-release-labels.md).

Every run should have a trace with the workflow-level result and timed spans for node execution, model requests, and tool calls. Preserve branch decisions, loop iterations, and node-level errors as inspectable events. Link from the test result to the corresponding trace view. See [traces](09-traces.md) for the trace experience and [README](README.md) for the guide map.

## Build the Support router workflow

Create a workflow named **Route ticket**. Set its required input to `ticket`. Drag in a Prompt node, select the saved **Support router** prompt and map `ticket` to its input. Pin the prompt to v2 for the first test. Choose the branching rules on the two outgoing connections.

```text
                           ┌─ billing   → Billing queue ─┐
ticket → Support router ───┤                             ├─→ queue
                           └─ technical → Tech queue ────┘
```

Return a single output named `queue`. The Billing queue branch returns `billing` and the Tech queue branch returns `technical`. Keep those values stable even when someone renames a node. Then attach a local mock lookup tool to one branch so the test can prove that only the selected action runs. In a [Table](05-tables.md), add a Workflow column, choose the saved workflow version, map `Ticket` to `ticket` and use `queue` as the value to compare with `Expected route`.

## Acceptance checks

- An empty ticket or broken mapping prevents execution and highlights the affected node.
- The candidate sends the invoice ticket to `billing` and a crash report to `technical`. The trace shows the selected branch and the skipped path. An unknown class produces a visible error.
- A failing tool marks its node failed and preserves earlier results. A tool loop stops at its limit.
- Editing a draft leaves the released graph unchanged. A Table run links each result to that row's workflow trace.

[Database example for this feature](13-data-models.md#workflow-definitions-and-runs)

---

[Guide home](README.md) · Previous — [Evaluations in Tables](06-evaluations-in-tables.md) · Next — [Request logs](08-request-logs.md)
