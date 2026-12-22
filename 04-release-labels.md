# Release labels

A release label gives a specific prompt or workflow version a stable name. A caller can request `production` or `candidate` and see exactly which version ran. Each item has its own labels. The UI must make the selected prompt and destination version clear before changing the pointer.

## Resolve a version

| Selection | Result for Support router |
| --- | --- |
| `production` | v1, even though a newer version exists |
| `candidate` or version 2 | v2 |
| No selector in the editor | Latest active version, currently v2 |
| Unknown label or version | An explicit error. Never silently use latest. |

For this build, accept either a number or a label per lookup. Resolve a label once at the start of a run. Save the resolved version with the result, including for workflows. A later label move affects future lookups. Keep prompt and workflow labels scoped to the selected item.

## Promote and roll back

The label selector lists the static labels available in the workspace and indicates the current version each label resolves to. A user can assign an existing label to the selected version, move a label from another version, or clear a label if allowed. Explain the effect in the confirmation step, including the old and new versions. Saving moves the pointer and leaves the prompt content intact. Refresh the history and header after success. On failure, retain the previous assignment and show the error.

To promote v2, move `production` from v1 to v2. To roll back, move it back to v1. Both labels can point to v2 at the same time. Neither operation creates a version. Refresh any cached label lookup. If someone else moved the label while the dialog was open, ask the user to review the new destination before trying again.

Create labels with an explicit name and reject duplicates on the same item. Prevent assigning a label to an archived or missing version. If a current assignment cannot resolve, show the problem where the label is used.

Snippets may also be resolved through static labels. Show the concrete snippet version behind the label in preview and report a missing or unresolved label with the snippet reference path. This allows a parent prompt to keep a stable snippet label while a user intentionally moves that label.

## Acceptance checks

- Initial state shows Support router v1 as production and v2 as latest candidate.
- Moving production to v2 changes production resolution to v2 while v1 content and both version numbers stay unchanged.
- Moving production back to v1 restores v1 resolution and leaves candidate on v2.
- Assigning a label already on v1 to v2 explains the reassignment and updates only after confirmation.
- A missing selector target cannot be selected, and an unresolved current target is visibly reported.

[Database example for this feature](13-data-models.md#prompt-versions-and-labels)

---

[Guide home](README.md) · Previous — [Playground](03-playground.md) · Next — [Tables](05-tables.md)
