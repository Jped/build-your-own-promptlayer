# API reference

Use the bundled [OpenAPI 3.1 specification](api/openapi.json) to check the public request and response formats. It is a copy of [the published specification](https://docs.promptlayer.com/openapi.json). You can read the file offline.

Choose operations by the user actions your app supports. You can implement the editor, navigation and canvas directly in your app. The public API covers only part of the UI. Keep examples and tests pointed at your own server.

## Where to start

| User action | Operation to look up |
| --- | --- |
| List, retrieve or render a prompt | `GET /prompt-templates` · `GET /prompt-templates/{identifier}` · `POST /prompt-templates/{identifier}` |
| Publish a version | `POST /rest/prompt-templates` |
| List, assign or move labels | `GET /prompt-templates/{identifier}/labels` · `POST /prompts/{prompt_id}/label` · `PATCH /prompt-labels/{prompt_label_id}` |
| Save and run a workflow | `POST /rest/workflows` · `PATCH /rest/workflows/{workflow_id_or_name}` · `POST /workflows/{workflow_name}/run` |
| Inspect one workflow run | `GET /workflow-version-execution-results` |
| Log a call and search requests | `POST /log-request` · `POST /api/public/v2/requests/search` |
| Ingest spans and inspect a trace | `POST /v1/traces` · `GET /api/public/v2/traces/{trace_id}` |
| Review request activity | `POST /api/public/v2/requests/analytics` |

## Tables and evaluations

Start with `POST /api/public/v2/tables`. List sheets with `GET /api/public/v2/tables/{table_id}/sheets`. The routes below are relative to `/api/public/v2/tables/{table_id}/sheets/{sheet_id}`.

| Action | Relative operation |
| --- | --- |
| Add columns and rows | `POST /columns` · `POST /rows` |
| Import a file or logged requests | `POST /imports/file` · `POST /imports/request-logs` |
| Run cells and inspect progress | `POST /cells/recalculations` · `GET /operations/{operation_id}` |
| Edit and calculate a scorecard | `PATCH /scorecard` · `POST /scorecard/recalculate` |
| Review evidence for one row | `GET /scorecard/rows/{row_index}` |
| Save a checkpoint and review scores | `POST /versions` · `GET /versions/score-history` |

Older dataset, report and evaluation routes remain in the reference for existing integrations. Skip them for this build.

## Existing SDKs

See the [Python SDK](https://github.com/MagnivOrg/prompt-layer-library) and [JavaScript / TypeScript SDK](https://github.com/MagnivOrg/prompt-layer-js) for client usage. No SDK implementation is required. Test the calls your application actually uses before assuming compatibility.

## Acceptance checks

- Requesting a version by label returns the same version the UI displays.
- A sheet run that has been accepted can be followed through completion or failure.
- An API-created request is visible in Request logs and links to its trace when supplied.

---

[Guide home](README.md) · Previous — [Import and export](11-import-export.md) · Next — [Database examples](13-data-models.md)
