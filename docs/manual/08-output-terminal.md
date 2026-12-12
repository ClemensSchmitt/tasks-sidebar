# Task output and terminals

1. Run your task from the board. Open **View → Terminal** in VS Code to inspect the command and its output.
2. If several terminals are open, select the one for the task you ran. A compound task can have several child terminals. Check the child named in the dependency failure first.
3. For messages from an extension or provider, open **View → Output** and select its channel if available.

The board shows task status and timing. Use the VS Code panels to read the underlying output.

The public VS Code task API exposes a task and its termination, but no task-specific
terminal or output handle. Tasks Sidebar therefore cannot associate a task card with a
particular terminal or output channel, including child tasks from a compound task.

Task history stores outcome and timing metadata; it does not persist stdout or stderr.
Whether VS Code retains a task's output depends on VS Code's own task and output state.

In remote workspaces, task execution, output and terminals belong to the active VS Code
workspace/remote extension-host environment. Tasks Sidebar does not copy remote output
locally or map remote process ids.

For lifecycle uncertainty, see [Execution lifecycle](03-execution-lifecycle.md) and
[Troubleshooting](09-troubleshooting.md).
