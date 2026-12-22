# Prompt registry

The registry is the workspace’s browsable collection of named prompts and snippets. Each row shows the prompt name, latest version, labels, and a way to open its version history. Search and filters narrow the list without changing prompt contents. Selecting a row opens its detail view, where versions are ordered newest first and the production label identifies the version currently used by production callers.

Use one running example throughout the interface. “Support router” v1 is production. It accepts a `ticket` variable and returns a route. A proposed v2 returns either `billing` or `technical` based on the ticket. A candidate version can be saved while v1 remains production.

A prompt detail view displays the selected version number, template type, variable names, release labels, and version list. Choosing a version updates the displayed content and metadata. “Edit” opens that version in the editor. Saving creates a new immutable version. Allow a short commit message describing the change. The registry’s latest-version indicator advances after a successful save. If the save fails validation, preserve the editor contents and identify the invalid field.

## Edit and preview

The editor supports plain text and ordered chat messages. Users can add, remove and reorder messages, change a role and preview the rendered sequence. Detect variables in `{{ticket}}` form for Jinja-style templates and `{ticket}` for f-string templates. Show the variables in a panel with editable sample values. Preserve the declared format on import. Missing values are shown before a test can run. A variable value supplied for preview belongs to that run and does not alter the saved template. Show unresolved variables clearly in rendered preview.

## Reuse snippets

Snippets are separately named registry entries. A prompt can include a reference such as `@@@routing_rules@@@`. Resolve references recursively when rendering a prompt and show the expanded text in preview while keeping the reference visible in the editor. Detect missing references, cycles, and unavailable requested versions, and block save with a useful reference path. Publish dependency snippets before a parent prompt. Support `@@@routing_rules@version_number:2@@@` for a pinned version and `@@@routing_rules@label:production@@@` for a label. An unqualified reference uses the latest available version. Make the resolved snippet version inspectable from the prompt detail view.

## Compare and restore

The version history supports comparison and restore. Selecting two versions opens a side-by-side diff of prompt text, message roles, variable names, model settings, tools, and output format. Added and removed values are highlighted, and unchanged fields are collapsed. Restore copies the chosen version into a new editable draft. Saving that draft creates a new version and leaves the source version intact.

## Acceptance checks

- Search for “Support router” returns the named entry, and opening v1 shows `ticket` and its production label.
- Editing v1 and saving creates v2 while v1’s content and production assignment remain unchanged.
- A prompt referencing an existing snippet previews expanded content and retains the reference token in the editor.
- A missing snippet blocks save and identifies its name.
- Comparing v1 and v2 highlights changed routing text. Restoring v1 and saving creates a later version.

---

[Guide home](README.md) · Previous — [Workspace shell](01-workspace.md) · Next — [Playground](03-playground.md)
