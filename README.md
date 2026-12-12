![Tasks Sidebar for Visual Studio Code. A running API test and a completed web build with their timing estimates.](docs/images/hero.png)

<p align="center">
  <a href="https://github.com/ClemensSchmitt/tasks-sidebar/releases/latest"><strong>Download the VSIX ↗</strong></a> &nbsp; · &nbsp;
  <a href="#quickstart">Quickstart</a> &nbsp; · &nbsp;
  <a href="#board-tour">Board tour</a> &nbsp; · &nbsp;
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

<table>
<tr>
<td width="50%" valign="top">

### Find a group of tasks

<img src="docs/images/tags.png" width="410" alt="Dark board with web selected in the Tags menu and two matching tasks">

Open **Tags** and select a tag. Each additional selection narrows the results. Combine **web** with the **Failed** filter to see which web checks need another run.

</td>
<td width="50%" valign="top">

### Search by pattern

<img src="docs/images/search.png" width="410" alt="Light board showing Build web client and Check types matched by a regular expression">

Turn on `.*` and enter `^(build|check)`. The pattern matches the start of a name, folder, group, provider or tag. Turn it off for plain text search.

</td>
</tr>
</table>

### Keep your daily tasks together

Drag a card to the top, or tab to **Move up** and press **Enter**. Switch to **Sort: elapsed** to find long runs. Choose **Sort: custom (drag)** to bring back your layout. The order stays in your workspace and leaves the task file untouched. [See the illustrated steps](docs/manual/05-search-filter-sort.md#sort-custom-drag).

### Read a run at a glance

| On the card | What to do |
| --- | --- |
| **Learning duration** | Let the task finish successfully. Its duration becomes the plan for the next run. |
| **Over plan** | Check Terminal for progress. The bar estimates elapsed time against the last success. |
| **Failed · exit code …** | Inspect the output, fix the cause and click **↻** on the card to run again. |
| **Running** | Use **■** to stop that execution or **↻** to request a stop followed by a fresh run. |

[Run states and restarts](docs/manual/03-execution-lifecycle.md) · [Timing and history](docs/manual/06-history-progress-persistence.md) · [Terminal and output](docs/manual/08-output-terminal.md)

## Choose where tasks live

| Scope | How to use it |
| --- | --- |
| **Project folder** | Click **＋** to create a shell task. Use the card’s pencil to jump to its definition in `.vscode/tasks.json`. |
| **Entire Workspace** | In a saved multi-root workspace, choose **Entire Workspace** to share a task across folders in the `.code-workspace` file. |
| **Global (user)** · 0.1.2+ | Use **Tasks: Open Global Tasks** to keep personal commands across local projects, even in an empty window. |
| **npm and other providers** | Run **Tasks: Toggle external task providers** from the Command Palette, then choose **External providers** on the board. |

**Want a command that asks for a filename or format each time?** From 0.1.3, global tasks accept `promptString` and `pickString`. [Build a reusable task with inputs →](docs/manual/13-global-tasks.md#ask-for-values-at-launch)

The images show the 0.1.3 board with sample data. Check the version beside **Tasks** if a command is missing. The [latest published VSIX](https://github.com/ClemensSchmitt/tasks-sidebar/releases/latest) may trail this branch.

## Help and reference

[Handbook](docs/manual/README.md) · [Missing tasks](docs/manual/09-troubleshooting.md) · [Keyboard controls](docs/manual/10-accessibility.md) · [Remote workspaces](docs/manual/11-compatibility-remote.md) · [Support](SUPPORT.md) · [Changelog](CHANGELOG.md) · [MIT license](LICENSE)
