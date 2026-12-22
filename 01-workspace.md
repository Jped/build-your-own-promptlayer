# Workspace shell

Build a single-workspace web app with a persistent left navigation rail, a compact top bar, and a main content area that can show lists, detail pages, editors, and side panels. Keep the active workspace name visible in the top bar. The user can move among areas without losing the current workspace context. A global search or command menu should find registry items and navigate directly to their detail page.

The primary navigation should include Registry, Playground, Tables, Request logs, Traces, Analytics, and Agent workflows. Registry is the home for prompts, snippets, and version history. Playground is for running prompt versions with inputs and comparing variants. Tables contain datasets and evaluation work. Request logs show individual calls. Traces show linked execution steps. Analytics summarizes usage and outcomes. The Agent workflows tab opens the visual builder for connecting steps, testing branches and inspecting runs. Keep each area’s title and selected item obvious. Use breadcrumbs for nested prompt and version pages, and make the parent prompt name clickable.

The Registry should use a unified list with type filters, search, and clear row actions. Selecting a prompt opens its version detail. Selecting a snippet opens its own version detail. The editor, history, label selector, and preview should use the same selected prompt context. Provide an empty state with a create action when a list has no entries, and a distinct no-results state when a filter matches nothing. Loading should preserve page structure with placeholders. Errors should offer a retry action.

## Reuse the same actions across screens

The **New** menu should offer Prompt, Snippet, Table, Workflow and Folder. Group them in the same registry with type filters. Opening a Table or Workflow from the registry or the navigation rail should take the user to the same editor. Let users move items between folders without breaking existing references.

The existing project stack is a good default. Starting fresh, React with TypeScript, a small Python API and a local database are sufficient. Give long Table runs a background worker once waiting for a request becomes a problem. A refresh should reconnect to the existing run. Never start a second run just because someone reloaded the page.

Keep pending edits visible on failure. Mark a draft as unsaved, warn before leaving it and distinguish saving a version from moving a release label.

## Acceptance checks

- Navigation reaches each named area and retains the workspace header.
- A prompt detail shows breadcrumbs back to Registry and its version history.
- Empty and filtered-empty lists show distinct actions and messages.
- Reloading a route renders the same local workspace data and selected page.

---

[Guide home](README.md) · Next — [Prompt registry](02-prompt-registry.md)
