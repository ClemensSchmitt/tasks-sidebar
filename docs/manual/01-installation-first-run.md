# Installation, first run and Task Board walkthrough

This chapter takes a new user from a VSIX file to the first successful task run, then identifies every visible Task Board area and explains which parts belong to Tasks Sidebar versus VS Code.

## Requirements

Tasks Sidebar requires **Visual Studio Code 1.85.0 or newer**. The package metadata declares this minimum and activation performs its own version check. If an older VS Code version loads the extension anyway, Tasks Sidebar shows an error containing the required and current versions and does not continue normal activation.

The extension declares `extensionKind: ["workspace"]`. In a local workspace it runs in the local extension host. In a remote workspace, VS Code may run it in the workspace/remote extension host; see [Compatibility, remote hosts and reconnects](11-compatibility-remote.md).

## Install from a VSIX

1. Download the `.vsix` from the [latest GitHub release](https://github.com/ClemensSchmitt/tasks-sidebar/releases/latest).
2. In VS Code open the Extensions view.
3. Open the Extensions `...` menu.
4. Choose **Install from VSIX...**.
5. Select the downloaded VSIX.
6. If VS Code asks for a reload, follow the prompt.
7. Open the **Tasks** Activity Bar container.

Check the version beside **Tasks** against the [changelog](../../CHANGELOG.md) if a feature is missing.

### Upgrade or reinstall

Installing a newer VSIX with VS Code's normal extension installer replaces the installed package for that profile/host. The release-candidate manual test procedure includes uninstall/reinstall as a separate smoke case, but that GUI test record is still pending. Do not treat the existence of the procedure as proof that the case has been run.

In remote workspaces, verify that the extension is installed in the active remote/workspace host rather than only locally. See [Remote hosts](11-compatibility-remote.md).

## Open the Task Board

Tasks Sidebar contributes an Activity Bar container titled **Tasks** and a webview named **Task board**. Opening it activates the extension.

At the top of the board you will see:

- **Tasks** — the board title.
- **Version badge** — the loaded extension package version.
- **Task count** — the number of distinct available task definitions, for example `0 tasks`, `1 task`, or `12 tasks`. The count is independent of the active search and filters.
- **Refresh** — re-runs task discovery.
- **Create task** — creates a shell task in the chosen location.
- **Open tasks.json** — opens the selected workspace folder's task file.

Task output and terminals are accessed from VS Code's Output and Terminal panels; the Task Board has no buttons for these surfaces.

Below the header:

- **Search** searches task name, provider/source, group, tag and workspace-folder name.
- **Tags** requires every checked tag. Use **Clear tags** to remove this restriction.
- **Filter** offers All, Running, Failed, Completed, Unknown / stale and External providers.
- **Sort** offers name, status, elapsed time, folder and custom order.

The external-provider toggle is **not** a toolbar button. Use **Tasks: Toggle external task providers** from the Command Palette or change `tasksSidebar.includeExternalTasks`.

## First workspace task

Open a project folder. Use **Tasks: Open tasks.json** to open or create `.vscode/tasks.json`. If the file already contains tasks, add just the object labeled `Example: Say hello` to its `tasks` array.

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Example: Say hello",
      "type": "shell",
      "command": "echo Hello from Tasks Sidebar",
      "problemMatcher": []
    }
  ]
}
```

Save the file. The board refreshes automatically. Click **▶** on **Example: Say hello** and check **Terminal** for `Hello from Tasks Sidebar`. A check mark and duration on the card indicate a successful run. If the card is missing, clear any filters and run **Tasks: Refresh**.

The board includes folder tasks, saved workspace tasks and [local global tasks](13-global-tasks.md). npm, extension, user and other external providers are opt-in. See [Task discovery, providers and identities](02-discovery-providers-identities.md).

## Understand a task card

<img src="../images/board.png" width="410" alt="Four task cards showing a running test, a successful build, a failed check and a task with no history">

A card can show:

- task name;
- provider/source such as `Workspace` or `npm`;
- group;
- workspace-folder name in multi-root workspaces;
- dependency/child information;
- concrete execution id while a run is represented;
- `Orphaned` if an older live execution no longer matches the current definition;
- runtime status;
- progress/plan information;
- Run, Stop, Restart and Edit actions when allowed.

The board does not use color alone to convey the important state: status text, glyphs and accessible labels carry the same core meaning.

### Run

For an idle workspace task, choose **Run** (the play button). Tasks Sidebar finds the current task definition through VS Code and calls the VS Code task API.

A successful process must have confirmed process-end evidence and exit code `0`. A non-zero exit code is failed. Missing exit/process-end evidence is never promoted to success.

### Stop

Choose **Stop** on a live execution. This is a request to terminate that concrete `TaskExecution`. The board enters **Stopping** until VS Code provides evidence about what happened.

A confirmed stop is shown as **Cancelled**. If the end cannot be confirmed within the bounded timeout, the run can become **Stale** instead. Stale means the extension can no longer prove the execution's state; it does **not** mean the extension proved the process terminated.

For the complete state model, see [Execution lifecycle, stop and safe restart](03-execution-lifecycle.md).

### Restart

Restart is safe stop-then-start behavior. It does not blindly launch another run on top of a live one. See [Execution lifecycle](03-execution-lifecycle.md).

## Empty and first-run states

### No workspace

In local windows, [global tasks](13-global-tasks.md) can appear even without an open folder. Open a folder to use project tasks.

### Workspace with no tasks

A valid workspace with no visible tasks shows an empty card with:

- **Create task**
- **Open tasks.json**
- **Refresh**

The hint explains that workspace and Tasks Sidebar global tasks are shown by default. External providers are opt-in.

### Filter produces no matches

This is different from having no tasks. The board shows **No matching tasks** and tells you to change search or filters.

### Invalid or unreadable tasks.json

A warning appears above the board when the task file cannot be read or VS Code reports JSON errors. The warning contains **Retry**. If a previous valid task list exists, the extension keeps useful last-good information visible where possible instead of clearing the board solely because refresh failed.

See [Troubleshooting and recovery](09-troubleshooting.md).

## Version, host and provider labels

The header's version is the package actually loaded by the extension host.

Host labels remain available in diagnostic and file/provider error messages. They are generated from VS Code's environment:

- no remote name: `Local extension host`;
- remote name present: `Remote · <name>`.

Each task card also shows its provider/source. Provider identity is important: two tasks may share a display name but still be distinct when source, scope or definition differs.

## What Tasks Sidebar owns

Tasks Sidebar owns:

- task-board presentation;
- default visibility of workspace tasks and local Tasks Sidebar global tasks;
- optional external-provider visibility;
- board search/filter/sort;
- its lifecycle/history interpretation;
- progress planning from previous successful runs;
- selecting a concrete execution for Stop;
- safe Restart policy;
- its warnings, retry surface and persistence metadata;
- editing/creating the workspace task file through VS Code APIs.

## What VS Code owns

VS Code owns:

- actual task execution;
- task provider implementation;
- compound-task orchestration;
- process/task events exposed to the extension;
- output and terminal selection through VS Code's own panels;
- workspace/remote file systems beneath `vscode.workspace.fs`;
- remote extension-host connectivity.

The Task Board does not expose output or terminal controls because VS Code does not provide task-specific handles for those surfaces.

## Disable or uninstall

Disabling or uninstalling the extension removes the Task Board functionality until the extension is enabled/installed again. Task definitions remain normal VS Code task configuration in the workspace; the extension does not own or delete those task definitions as part of uninstall.

History and card order are workspace metadata. Back up your task definitions separately, including the [global tasks file](13-global-tasks.md) if you use it.

## Next steps

- [Discovery, external providers, duplicate handling and identities](02-discovery-providers-identities.md)
- [Execution lifecycle, Stop and Restart](03-execution-lifecycle.md)
- [Commands, settings and tasks.json workflows](07-commands-settings-tasks-json.md)
- [Troubleshooting](09-troubleshooting.md)
- [Compatibility and remote hosts](11-compatibility-remote.md)
