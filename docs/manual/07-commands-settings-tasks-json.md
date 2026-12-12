# Commands, settings and tasks.json workflows

This chapter documents every command and setting contributed by Tasks Sidebar and the exact workspace-file behavior behind editing and task creation.

## Command reference

| Command Palette title | Command id | What it does |
| --- | --- | --- |
| Tasks: Refresh | `tasksSidebar.refresh` | Refresh discovery and publish a new board snapshot. |
| Tasks: Open tasks.json | `tasksSidebar.openTasksJson` | Open/create the selected workspace folder's `.vscode/tasks.json`. |
| Tasks: Open Global Tasks | `tasksSidebar.openGlobalTasks` | Open or initialize the [global configuration](13-global-tasks.md). |
| Tasks: Create task | `tasksSidebar.createTask` | Append a shell task to a folder, saved workspace or global file. |
| Tasks: Toggle external task providers | `tasksSidebar.toggleExternalTasks` | Toggle `tasksSidebar.includeExternalTasks` at workspace scope. |

The extension registers all five commands on activation.

The board also exposes buttons for Refresh, Open tasks.json and Create task. The external-provider toggle is Command Palette/setting based, not a board toolbar button.

## Setting reference

### tasksSidebar.includeExternalTasks

Type: Boolean  
Default: `false`

Folder tasks, saved workspace tasks and local global tasks remain available with this setting off.

When true, npm, user, extension and other external/provider tasks can also appear.

The toggle command updates this setting with `ConfigurationTarget.Workspace`.

A configuration update error is reported to the user rather than silently changing only in memory.

See [Task discovery and providers](02-discovery-providers-identities.md).

## Tasks: Refresh

Refresh asks the board to publish current state.

A publish can:

- read `tasksSidebar.includeExternalTasks`;
- discover tasks;
- recover per-provider tasks after aggregate discovery failure;
- reconcile live executions;
- reconcile persisted observations;
- load dependency specs;
- read tasks.json diagnostics;
- update last-good snapshots;
- render the webview.

Refresh results are revision-ordered so an older slow refresh cannot overwrite a newer one.

Saving any workspace document whose URI path ends in `/.vscode/tasks.json` also triggers refresh automatically.

## Tasks: Open tasks.json

### Single-root workspace

If one workspace folder is open, the command uses that folder.

It builds:

```text
<workspace>/.vscode/tasks.json
```

If the file does not exist:

1. create `.vscode`;
2. create `tasks.json` with:

```json
{
  "version": "2.0.0",
  "tasks": []
}
```

3. open it in the editor.

### Multi-root workspace

If more than one workspace folder is open and the command is invoked without a specific card, Tasks Sidebar shows a Quick Pick containing folder name + URI.

Choosing a folder opens/creates that folder's task file.

Canceling the picker makes no changes.

### Card Edit action

<img src="../images/edit-tasks.png" width="410" alt="Toolbar buttons to create a task (1) and open a folder file (2), and a card pencil to edit one definition (3)">

1. Click **＋** to create a shell task.
2. Click the **toolbar pencil** to open a folder's `.vscode/tasks.json`.
3. Click the **card pencil** to edit a specific task. On a **Global · Tasks Sidebar** card, this opens the [shared local file](13-global-tasks.md) and selects that task.

The extension resolves the task again and selects its unique definition in the correct file. Folder tasks open their own `.vscode/tasks.json`; workspace-scoped tasks open the active `.code-workspace` file and select the object in `tasks.tasks`.

Navigation preserves the document exactly, including JSONC comments and trailing commas. Same-named tasks in another folder or another configuration section are never selected. Missing/renamed labels, duplicate labels in the same task array and duplicate JSON properties are treated as ambiguous; check the reported file and refresh the board.

### External task

An external-provider task has no guaranteed workspace tasks.json owned by Tasks Sidebar.

If an edit request targets such a task, the extension warns:

**This task is provided externally and has no editable workspace definition.**

### No workspace

The command reports:

**Open a workspace before editing tasks.json.**

### File errors

Stat/create/write/open/show failures are caught and reported with the operation that failed, such as checking, creating the folder, creating the file, opening the file or showing it.

The operation uses `vscode.workspace.fs` and VS Code URIs, so in a remote workspace it targets the remote workspace filesystem rather than constructing a local OS path.

## Tasks: Create task

This workflow creates a simple shell task, not an arbitrary VS Code task schema editor.

### Step 1: choose a storage target

In a saved workspace, the Quick Pick offers **Entire Workspace**, with the active `.code-workspace` URI, followed by each workspace folder with its name and URI.

**Entire Workspace** appends to the workspace file's `tasks.tasks` array. Choosing a folder appends to that folder's `.vscode/tasks.json`.

Local windows also offer **Global (user)**. Unsaved workspaces omit **Entire Workspace**. A single available folder or global target is selected automatically. See [Global tasks](13-global-tasks.md) for file locations and input prompts.

### Steps 2–3: enter a label and shell command

The **Task label** and **Shell command** prompts reject blank input. Canceling any picker or input makes no changes.

### Step 4: validate the configuration

The selected file must contain a valid JSONC object. Duplicate JSON properties and non-object/non-array task sections are rejected rather than overwritten. Existing task configurations must use version `2.0.0`.

Missing task sections are initialized with `version: "2.0.0"` and a `tasks` array. A missing folder task file is created; a missing saved workspace file is reported as an error.

Save or revert existing unsaved changes before creating a task. If the buffer changes during creation, the extension stops instead of saving unrelated changes.

### Step 5: append and save

The new entry is:

```json
{
  "label": "<your label>",
  "type": "shell",
  "command": "<your command>"
}
```

Targeted JSONC edits preserve comments, existing task data and other workspace configuration. Formatting around the insertion may change. The file is opened, saved and the board refreshed; a created workspace task appears at workspace scope and can be run from its card.

Errors name the affected file and include the syntax, structure, permission or save failure. Review any unsaved editor changes after a save failure before retrying.

## Invalid tasks.json

There are two relevant paths.

### Board discovery/diagnostics

The board checks VS Code diagnostics for the task-file URI. If there are errors it can show a warning such as:

```text
<host> · <folder>: tasks.json has N errors. Fix the JSON syntax and retry.
```

Retry is available and the last-good task list can remain visible where possible.

### Create task

Create task parses the file directly. Invalid JSONC or an invalid top-level `tasks` structure causes creation to fail and reports:

**The task could not be created in `<file URI>`.**

The message includes the underlying error and an actionable recovery hint when available.

## Valid VS Code task syntax examples

### Simple shell task

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Build",
      "type": "shell",
      "command": "npm run build",
      "problemMatcher": []
    }
  ]
}
```

### Process task

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Node version",
      "type": "process",
      "command": "node",
      "args": ["--version"],
      "problemMatcher": []
    }
  ]
}
```

### Sequential dependencies

```json
{
  "version": "2.0.0",
  "tasks": [
    { "label": "compile", "type": "shell", "command": "npm run compile" },
    { "label": "test", "type": "shell", "command": "npm test" },
    {
      "label": "verify",
      "type": "shell",
      "command": "echo verified",
      "dependsOn": ["compile", "test"],
      "dependsOrder": "sequence"
    }
  ]
}
```

See [Compound tasks and dependencies](04-compound-tasks-dependencies.md).

## Tasks Sidebar tags

Add an optional string array to a workspace task definition:

```json
{
  "label": "Run smoke tests",
  "type": "shell",
  "command": "npm test",
  "tags": ["verification", "smoke"]
}
```

Save `tasks.json` and look for the badges on the card. Tags are trimmed, deduplicated and matched without regard to case. Open **Tags** and select both **verification** and **smoke** to see tasks with both tags. Choose **Clear tags** to remove the restriction. You can combine tags with search and status filters.

Use a folder's `.vscode/tasks.json` or the [Tasks Sidebar global file](13-global-tasks.md) for tags. The board does not read tags from tasks stored in a `.code-workspace` file.

Tags only affect how the board displays and filters tasks. VS Code may flag `tags` as an unknown property in `.vscode/tasks.json`. Tasks Sidebar ignores that specific diagnostic in its own task-file warning.

## Standard VS Code task ownership

For workspace tasks, VS Code supplies the task schema. The separate [global tasks file](13-global-tasks.md) supports a subset of these options.

VS Code owns:

- validation of task types/providers;
- variables such as `${workspaceFolder}`;
- problem matchers;
- presentation options;
- platform-specific task syntax;
- provider-specific task definitions;
- compound execution behavior.

Use the standard VS Code task documentation for schema capabilities. Tasks Sidebar reads/runs the tasks that VS Code exposes.

## File and URI behavior on remote hosts

All task-file access uses VS Code URI/workspace APIs:

- `vscode.Uri.joinPath`
- `vscode.workspace.fs.stat`
- `readFile`
- `createDirectory`
- `writeFile`
- `openTextDocument`

Therefore a WSL, Dev Container or Remote SSH workspace uses the active workspace filesystem as supplied by VS Code.

Support status for those host classes remains best-effort until their manual smoke rows are completed. See [Compatibility and remote hosts](11-compatibility-remote.md).

## Related chapters

- [Discovery and providers](02-discovery-providers-identities.md)
- [Compound tasks](04-compound-tasks-dependencies.md)
- [Troubleshooting tasks.json](09-troubleshooting.md)
- [Compatibility and remote hosts](11-compatibility-remote.md)
