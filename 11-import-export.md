# Import and export

Exports help with review, migration, and rebuilding. Keep a source copy for comparison. An export is a snapshot and may omit relationships or behavior.

## Prompt exports

1. Offer a dry run. Read headers by name and use a CSV parser that supports quoted newlines. Count prompts and versions per workspace. Show malformed rows, unresolved references and conflicts before writing. Let the user choose a workspace.
2. Group by `workspace_id` and `prompt_id`. Use `version_id` to recognize repeated imports. Preserve `prompt_name`, `version` and `archived`. Parse `prompt_template_json`, `model_json` and `metadata_json` without losing chat roles, tools or unknown fields. Treat missing model settings as unconfigured. Some files also include commit messages, parent versions or folders.
3. Create all versions before connecting snippets and labels. Use `is_snippet` and `snippet_references_json` where available. Restore `release_labels_json` to the exact version on each row. Never infer `production` from `is_latest_active`.
4. Skip identical rows on reimport. Ask before resolving conflicts. Verify the number of versions, render a sample and show a downloadable summary of skipped or invalid rows.
5. Offer a prompt export that preserves version history and dependencies. Exclude credentials. Use JSON for a complete prompt bundle or CSV with complex fields encoded as JSON.

## Importing into Tables

Use CSV upload to create rows in a sheet. Prepare a header row with clear names, then include one example per subsequent row. For Support router, columns might represent ticket text and expected route. After upload, inspect the imported rows and map the prompt’s input variable to the ticket column. Add computed output and evaluation columns separately.

Keep the two import actions separate. Prompt exports restore the Registry. A sheet CSV supplies example rows. Neither should fabricate historic requests, traces or evaluations.

## Portable export checks

1. Confirm headers, row counts, quoting, and Unicode text survive CSV round-trip.
2. Parse JSON-valued cells and verify they remain valid JSON strings after export and import.
3. Preserve prompt and version identifiers, and check that static labels point to intended versions.
4. Import the test examples into a Table, inspect each row, and map inputs before running computed columns.
5. Compare a sample of exported values with the source, including multiline prompt text and empty fields.

For Table-level import and export behavior, see [Tables](05-tables.md). For version selection, see [Release labels](04-release-labels.md).

---

[Guide home](README.md) · Previous — [Analytics](10-analytics.md) · Next — [API reference](12-api-reference.md)
