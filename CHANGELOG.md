# Changelog

This log follows the versions in the repository. Check [GitHub Releases](https://github.com/ClemensSchmitt/tasks-sidebar/releases) for published VSIX files. A version heading can appear here before its download is available.

## 0.1.4

- Save named task views with your search, regex mode, status, tags and sort order. Each workspace remembers your views and restores the last selected view when you reopen it (#111).
- Skip missing optional global task files without showing a warning (#111).

## 0.1.3

- Resolve `${input:id}` prompts and choices when launching global shell and process tasks (#108).

## 0.1.2

- Define account-wide shell and process tasks in a shared `tasks.json`. Open it with **Tasks: Open Global Tasks** or choose **Global (user)** when creating a task. Global tasks appear in local VS Code windows, including windows without an open folder (#103).
- Use a consistent dropdown design for Filter, Tags, and Sort, with keyboard navigation and visible focus in light, dark, and high-contrast themes (#100).

## 0.1.1 — 2026-11-20

- Refresh the README with screenshots and a copyable tasks.json demo.

## 0.1.0 — 2026-11-12

- Precisely select workspace-scoped task definitions in `.code-workspace` files, with safe handling of duplicate labels and JSONC (#89).
- Offer **Entire Workspace** when creating tasks; preserve comments and existing configuration in both workspace and folder task files (#93).
- Replace the extension-host label in the sidebar header with the number of distinct available tasks (#95).
- Use an anchored, scrollable multi-select Tags dropdown with up to five visible options, preserving existing AND filtering (#96).
- Remove the native X/clear button from the task search input while preserving the regex toggle and keyboard editing (#90).

## 0.0.9 — 2026-11-03

- Restore task discovery across multi-root workspaces, including tasks stored in the workspace file (#88).

## 0.0.8 — 2026-11-02

- Add regular expression search, filtering by multiple required tags and a custom task order saved per workspace (#86).
- Start task discovery before the board opens so the first view can use cached results.

## 0.0.7 — 2026-10-19

- Add optional task tags in `tasks.json`, display tags on cards, and filter or search tasks by tag (PR #77).
- Show durations only for successful completed runs; failed, cancelled, unknown, stale and recovered attempts do not display attempted durations (PR #76).
- Remove unreliable task output and terminal toolbar controls; use the VS Code Output and Terminal panels directly (PR #75).
- Remove the redundant task search clear button and improve editing of the selected task definition in `tasks.json` (PRs #74, #68).
- Expand the user handbook, troubleshooting guidance, accessibility and remote-host documentation.
- Improve CI efficiency by sharing one packaged VSIX across the compatibility matrix and retaining gated release verification (PR #66).

## 0.0.6 — 2026-10-01

- Track task executions by their concrete VS Code execution, including independent controls for parallel runs.
- Add safe stop-then-start restart behavior and explicit running, stopping, waiting, failed, cancelled, unknown, and stale outcomes. Missing process-end evidence is not reported as success.
- Improve task discovery recovery, dependency visibility, and history restoration across extension-host reloads.
- Add search, filtering and sorting, workspace-folder/provider details, and task creation from the board.
- Add a VS Code compatibility guard, automated runtime and Extension Host coverage, and a cross-platform CI/release validation workflow.
- Improve keyboard focus, accessible labels, reduced-motion and theme-aware UI hooks. Manual screen-reader and theme verification remains a follow-up.

## 0.0.5 — 2026-08-18

- Publish the initial VSIX release of Tasks Sidebar through GitHub Releases.
- Show workspace tasks in an Activity Bar view, with run/stop controls, elapsed time, a runtime plan based on previous successful runs, and workspace-persisted history.
- Allow users to open `.vscode/tasks.json` and opt in to external task providers.
