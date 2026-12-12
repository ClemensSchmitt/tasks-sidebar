# Global tasks

[Handbook](README.md) · **0.1.2+** · Local VS Code windows

Use a global task for a command you want in every project on this computer. Use a folder task for commands that belong in the repository.

## Create your first personal command

1. Open a trusted local project and run **Tasks: Create task** from the Command Palette.
2. Select **Global (user)** if asked. Enter **Hello** and then `echo Hello from a global task`.
3. Run **Hello** and check Terminal. Open another local folder under the same OS account. The same card should appear there with the **Global · Tasks Sidebar** source.
4. To change it, click the card’s pencil, edit the command and save. Use **Tasks: Refresh** if needed.

Local windows share the definition. Each workspace keeps its own [run history and custom order](06-history-progress-persistence.md).

## Where the file lives

| Platform | Configuration file |
| --- | --- |
| Windows | `<WindowsHome>\.vscode\extensions\tasksidebar\tasks.json` (typically `C:\Users\<WindowsUsername>\.vscode\extensions\tasksidebar\tasks.json`) |
| macOS and Linux | `~/.vscode/extensions/tasksidebar/tasks.json` |

The extension resolves the home directory at runtime, including redirected Windows homes. Local VS Code windows under the same OS account share this file across folders and VS Code profiles, including windows with no folder open. Each OS account has its own file by default. Remote SSH, WSL and Dev Containers cannot access this local configuration through the workspace extension host. Open a local VS Code window to use or edit it.

Use VS Code-style JSONC with version `2.0.0` and a `tasks` array. Give each task a unique label. Conflicting commands under the same label hide both definitions until you resolve the conflict. Shell and process tasks support commands, arguments, working directories, environment variables, shell options, Windows/macOS/Linux overrides, named problem matchers, terminal presentation options and Tasks Sidebar tags.

```jsonc
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Global: Hello",
      "type": "shell",
      "command": "echo Hello from a global task",
      "problemMatcher": [],
      "tags": ["Shared"]
    }
  ]
}
```

- The default working directory is your home. Absolute `options.cwd` values work as written. Relative ones are resolved from your home. Where VS Code restricts terminals in empty windows to the VS Code home directory, open a folder before using a different working directory.
- `${workspaceFolder}` and `${workspaceFolderBasename}` require a single local folder. In a multi-root window, use a unique folder name such as `${workspaceFolder:repo-a}`. For an empty window, use `${userHome}` or an absolute path. The file also supports `${env:NAME}` and `${pathSeparator}`.
- Global tasks run when explicitly started in a trusted window. Named problem matchers require a single local workspace folder because VS Code may resolve their paths against it. Compound dependencies, inline problem matchers, and editor- and command-dependent variables are unavailable.
- **Tasks: Open User Tasks** is VS Code's own user-task command and uses a separate file. **Tasks: Toggle external task providers** controls those and other external providers. Tasks Sidebar global tasks remain visible with that setting off.

## Ask for values at launch

**0.1.3+** · This example needs Node.js on your PATH. It prints two arguments without opening the file.

1. Run **Tasks: Open Global Tasks**. Use the example below in an empty configuration. For an existing file, merge the entries into the top-level `inputs` and `tasks` arrays.
2. Save, then run **Show selection**. Enter a path containing spaces and choose **Oracle dump**.
3. Check Terminal for the path as one argument and `dmp` as the other. Run again to choose different values.

<img src="../images/global.png" width="410" alt="Show selection with a shared tag and the Global · Tasks Sidebar source">

Use `${input:id}` in a global shell or process task and define that ID in the file’s top-level `inputs` array. VS Code prompts once per referenced ID on each launch. Canceling a prompt cancels the launch. Process arguments remain separate, including paths with spaces. For shell tasks, pass values in `args` and use VS Code shell quoting objects as needed.

```jsonc
{
  "version": "2.0.0",
  "inputs": [
    { "id": "dump", "type": "promptString", "description": "Path to the dump", "default": "C:\\My Dumps\\export.zip" },
    {
      "id": "format",
      "type": "pickString",
      "description": "Dump format",
      "options": ["zip", { "label": "Oracle dump", "value": "dmp" }],
      "default": "zip"
    }
  ],
  "tasks": [
    {
      "label": "Show selection",
      "type": "process",
      "tags": ["shared"],
      "command": "node",
      "args": ["-e", "console.log(process.argv.slice(1))", "${input:dump}", "${input:format}"]
    }
  ]
}
```

Missing, duplicate, or invalid referenced inputs prevent launch. Pick defaults match an option’s value. Inputs of type `command` are unsupported.

## Back up your global tasks

The fixed `tasksidebar` folder has no version suffix or extension manifest. Tasks Sidebar never removes it as part of installation, update or uninstall. VS Code manages the enclosing `extensions` directory. Keep a backup if you use cleanup tools or routinely replace that directory.
