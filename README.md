![Tasks Sidebar for Visual Studio Code. A running API test and a completed web build with their timing estimates.](docs/images/hero.png)

<p align="center">
  <a href="https://github.com/ClemensSchmitt/tasks-sidebar/releases/latest"><strong>Download the VSIX ↗</strong></a> &nbsp; · &nbsp;
  <a href="#quickstart">Quickstart</a> &nbsp; · &nbsp;
  <a href="#board-tour">Screenshot guides</a> &nbsp; · &nbsp;
  <a href="docs/manual/README.md">Handbook</a>
</p>

**Tasks Sidebar** turns your VS Code tasks into a live board. Start a build, check which test failed and restart a watcher without switching terminals. Keep your existing `.vscode/tasks.json`.

## Quickstart

1. Download the `.vsix` from [GitHub Releases](https://github.com/ClemensSchmitt/tasks-sidebar/releases/latest). In VS Code **1.85+**, open **Extensions → … → Install from VSIX…** and select the file.
2. Open a project folder and select **Tasks** in the Activity Bar. If you already have tasks, skip to step 4.
3. Click **＋** and choose your folder if prompted. Enter `Hello` as the label and `echo Hello from Tasks Sidebar` as the shell command.
4. Click **▶** on the card. Check the message in **Terminal**, then look for the check mark and duration on the card.

<details>
<summary><strong>Try a build and test sequence with no project dependencies</strong></summary>

Save this as `.vscode/tasks.json` in a scratch folder. If you already have a file, append the three objects to its `tasks` array. The commands print sample messages so you can try the workflow on Windows, macOS or Linux.

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Build web client",
      "type": "shell",
      "command": "echo Building web client",
      "tags": ["web", "build"],
      "problemMatcher": []
    },
    {
      "label": "Check types",
      "type": "shell",
      "command": "echo Checking types",
      "tags": ["web", "quality"],
      "problemMatcher": []
    },
    {
      "label": "Verify web",
      "dependsOrder": "sequence",
      "dependsOn": ["Build web client", "Check types"]
    }
  ]
}
```

Run **Verify web** to start both steps in order. Select **Tags → web** to see just the two child tasks. Add **quality** to narrow the list to **Check types**. [Learn how dependencies work](docs/manual/04-compound-tasks-dependencies.md).

</details>

## Board tour

The numbers below each screenshot identify the controls. Select an image for a closer look. The [quickstart example](#quickstart) includes both web tasks. The screenshots also show a running API test and a failed check to illustrate the controls for those states.

<table>
<tr>
<td width="50%" valign="top">

### Create or edit a task

<a href="docs/images/edit-tasks.png"><img src="docs/images/edit-tasks.png" width="410" alt="Toolbar plus (1), toolbar pencil (2) and task card pencil (3)"></a>

1. Click **＋** to create a shell task. Choose a location if prompted, then enter a label and command.
2. Use the **toolbar pencil** to open the folder’s `tasks.json`.
3. Use the **card pencil** to jump to that task’s definition.

</td>
<td width="50%" valign="top">

### Run, stop or restart

<a href="docs/images/run-controls.png"><img src="docs/images/run-controls.png" width="410" alt="Run on Build web client (1), Stop (2) and Restart (3) on API integration tests"></a>

1. Click **▶** on **Build web client** to start it. Follow the output in Terminal.
2. Click **■** on the running API test to stop that execution.
3. To run it again instead, click **↻** on its card. The board requests a stop before starting a fresh run.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Filter by tags

<a href="docs/images/tags.png"><img src="docs/images/tags.png" width="410" alt="Tags menu (1), selected web tag (2) and Clear tags (3)"></a>

1. Open **Tags**.
2. Select **web** to see both web tasks. Add **quality** to keep only **Check types**. A task must have every selected tag.
3. Choose **Clear tags** to remove the tag filter.

</td>
<td width="50%" valign="top">

### Search with regex

<a href="docs/images/search.png"><img src="docs/images/search.png" width="410" alt="Regex toggle (1) and search field (2) matching Build web client and Check types"></a>

1. Click `.*` to enable regular expressions.
2. Enter `^(build|check)` to find names, folders, providers, groups or tags starting with either word. Matching ignores case.

Click `.*` again to return to plain text search.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Reorder your cards

<a href="docs/images/order.png"><img src="docs/images/order.png" width="410" alt="Custom sort (1) and Move up (2) on API integration tests"></a>

1. Choose **Sort: custom (drag)**.
2. Drag **API integration tests** above **Build web client**, or tab to its **↑ Move up** button and press **Enter**.

Switch to **Sort: name**, then back to **custom**. Your workspace remembers the order without changing `tasks.json`.

</td>
<td width="50%" valign="top">

### Retry a failed task

<a href="docs/images/failed.png"><img src="docs/images/failed.png" width="410" alt="Failed filter (1), exit code 2 (2) and Restart (3) on Check types"></a>

1. Choose **Failed** in the status filter.
2. Read the exit code on the card. Open **Terminal** to find the error and fix its cause.
3. Click **↻** to retry. Choose **All tasks** to see the card after it succeeds.

</td>
</tr>
</table>

[More on search, sorting and keyboard controls](docs/manual/05-search-filter-sort.md)

### Read a run at a glance

| On the card | What to do |
| --- | --- |
| **Learning duration** | Let the task finish successfully. Its duration becomes the plan for the next run. |
| **Over plan** | Check Terminal for progress. The bar estimates elapsed time against the last success. |
| **Failed · exit code …** | Inspect the output, fix the cause and click **↻** on the card to run again. |
| **Elapsed time** | Use **■** to stop that execution or **↻** to request a stop followed by a fresh run. |

[Run states and restarts](docs/manual/03-execution-lifecycle.md) · [Timing and history](docs/manual/06-history-progress-persistence.md) · [Terminal and output](docs/manual/08-output-terminal.md)

## Choose where tasks live

| Scope | How to use it |
| --- | --- |
| **Project folder** | Click **＋** to create a shell task. Use the card’s pencil to jump to its definition in `.vscode/tasks.json`. |
| **Entire Workspace** | In a saved `.code-workspace`, choose **Entire Workspace** to share a task across folders in the `.code-workspace` file. |
| **Global (user)** · 0.1.2+ | Use **Tasks: Open Global Tasks** to keep personal commands across local projects, even in an empty window. |
| **npm and other providers** | Run **Tasks: Toggle external task providers** from the Command Palette, then choose **External providers** on the board. |

**Want a command that asks for a filename or format each time?** From 0.1.3, global tasks accept `promptString` and `pickString`. [Build a reusable task with inputs →](docs/manual/13-global-tasks.md#ask-for-values-at-launch)

The images show the 0.1.3 board with sample data. Check the version beside **Tasks** if a command is missing. The [latest published VSIX](https://github.com/ClemensSchmitt/tasks-sidebar/releases/latest) may trail this branch.

## Help and reference

[Handbook](docs/manual/README.md) · [Missing tasks](docs/manual/09-troubleshooting.md) · [Keyboard controls](docs/manual/10-accessibility.md) · [Remote workspaces](docs/manual/11-compatibility-remote.md) · [Support](SUPPORT.md) · [Changelog](CHANGELOG.md) · [MIT license](LICENSE)
