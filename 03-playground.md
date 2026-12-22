# Playground

The playground lets a user run a saved prompt version with chosen inputs and inspect its output without changing the prompt. It opens from a prompt version or as a standalone workspace where a prompt and version can be selected. Keep the selected version visible beside the prompt name so a test result is attributable to a specific version.

Use the running example “Support router”. Version 1 is production. Version 2 is a candidate that returns `billing` or `technical` for the `ticket` variable. Let the user select either version, enter a ticket such as “I was charged twice.”, and run it. Each run records the selected version, input values, model settings, and result in the current playground session.

## Configure the run

Render the template with an input panel derived from its variables. Text variables use text inputs. Show required variables that have no value and disable Run until they are supplied. Preserve entered values when switching between versions that share variable names. If a variable is absent from the selected version, do not silently pass it. Chat templates show their ordered messages and roles, with the rendered messages available for inspection.

Model configuration exposes the prompt’s default provider/model and supported generation controls. A temporary override is clearly marked and applies only to the current run. Tool configuration lists each tool’s name, description, and input schema. Allow enabling or disabling an available tool for a run and show tool calls and results in sequence. Output configuration displays the selected format, including JSON schema when configured. Validate structured output and show parse or schema errors alongside the raw response. Never imply that an override has been saved to the prompt.

## Compare variants

Run variants over the same input. Add a variant by choosing another version or duplicating the current setup, then edit that variant’s model, tool selection, or output configuration. Show each variant in its own result column with a shared input summary. Run all variants together, report per-variant failures without hiding successful results, and allow rerunning one variant. Name variants with short editable labels. Removing a variant removes it from the current comparison only.

## Inspect and save

Show partial output as it arrives when the provider supports streaming. Stopping a stream leaves the partial response marked incomplete. Count the stream as one request. Results include rendered input, response, latency, token counts when available, estimated cost when known, and error detail. A failed run remains visible and can be retried. Allow edits to a working copy. **Save as new version** opens the editor with the chosen variant and a summary of its changes. Confirm which overrides to keep. A playground run itself must not create a new prompt version or move a release label. Users can copy a result or open the associated request log.

## Acceptance checks

- Running v2 with “I was charged twice.” shows the supplied `ticket` and a result of `billing` when the model returns that route.
- An empty required `ticket` disables Run and identifies the missing input.
- Two variants run against the same ticket and show separate outcomes, including one error if one run fails.
- A JSON output violation shows the raw response and validation error.
- Changing a temporary model override leaves the saved version and its label unchanged.

For prompt authoring, see [prompt registry](02-prompt-registry.md). For release assignment, see [release labels](04-release-labels.md).

---

[Guide home](README.md) · Previous — [Prompt registry](02-prompt-registry.md) · Next — [Release labels](04-release-labels.md)
