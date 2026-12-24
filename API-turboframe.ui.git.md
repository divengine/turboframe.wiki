# `turboframe.ui.git`

Source: [turboframe/ui/git.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/ui/git.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

The Git menu: what changed, the history, the branches, and git run for them.

`GitMixin` is part of the application. A folder inside a git repository gets:

- **Git > Changes**: the files that changed, in their areas (conflicts, staged,
  changes, untracked), the diff of the focused one beside them. Space stages or
  unstages it (on an area: all of it), Enter opens it, Del throws its changes
  away, Ctrl+K commits; Alt+F10 also stages or unstages everything, amends,
  stashes and aborts a merge;
- **Git > History**: the commits with the graph of their branches; under the
  list, the focused commit (its message, who, when, the files); Enter shows its
  diff. **File history**: only the commits of the file being edited;
- **Git > Branches**: local and remote, and the stashes; Enter switches to a
  branch (or brings a stash back), Ins makes a new one, Del deletes one;
  Alt+F10 merges one into the current branch;
- **Commit**, **Pull**, **Push**, **Fetch**: git does them, pull, push and
  fetch under the progress box, its output in the "Git" window (a
  `LogWindow`); **Diff of the file**: the file being edited against the last
  commit; **Blame**: who changed each line of it last.

A merge that stops on conflicts opens Changes on them: each is solved in its file, Space marks it solved, and Ctrl+K commits the merge. Editors whose files git changed (a discard, a switch, a pull, a stash) read them again when they hold no unsaved changes; the others are named in a notification.

The explorer marks changed files (`M`, `A`, `?`...) and the folders that hold them, and its window says on its bottom border the branch and how far it is from its upstream (`main ↑1 ↓2`) and how many files changed; editors mark changed lines in their gutter. `start_git_watch()` reads the state every `GIT_REFRESH` seconds, and after every Git action, in the background.

`GIT_FEATURES` says what the application offers: by default everything; `frozenset()` leaves the windows that read (Changes with stage and commit, History, the diffs) and nothing destructive or remote. The commands, the local menus' items and the keys of a feature that is not there are not offered. `git_menu_items()` gives the Git menu for the application's menu bar.

The application's parts are hooks of `GitMixin` with defaults (for `turboframe.ui.editor` and `turboframe.ui.explorer`): `git_folder()`, `editors()`, `open_file(path)` (async), `explorer_tree()` and `git_border_window()`, `place_git_window(window)` and `place_git_log(window)`, `show_git_status(state)`. The application sets `DiffView.store` and `DiffView.syntax` (`turboframe.ui.diffview`).

## Contents

[`FEATURES`](#features), [`CM_GIT_CHANGES`](#cm_git_changes), [`CM_GIT_HISTORY`](#cm_git_history), [`CM_GIT_BRANCHES`](#cm_git_branches), [`CM_GIT_COMMIT`](#cm_git_commit), [`CM_GIT_PULL`](#cm_git_pull), [`CM_GIT_PUSH`](#cm_git_push), [`CM_GIT_FETCH`](#cm_git_fetch), [`CM_GIT_DIFF_FILE`](#cm_git_diff_file), [`CM_GIT_FILE_HISTORY`](#cm_git_file_history), [`CM_GIT_BLAME`](#cm_git_blame), [`CM_GIT_STAGE`](#cm_git_stage), [`CM_GIT_STAGE_ALL`](#cm_git_stage_all), [`CM_GIT_UNSTAGE_ALL`](#cm_git_unstage_all), [`CM_GIT_DISCARD`](#cm_git_discard), [`CM_GIT_OPEN`](#cm_git_open), [`CM_GIT_AMEND`](#cm_git_amend), [`CM_GIT_SWITCH`](#cm_git_switch), [`CM_GIT_NEW_BRANCH`](#cm_git_new_branch), [`CM_GIT_DELETE_BRANCH`](#cm_git_delete_branch), [`CM_GIT_DIFF`](#cm_git_diff), [`CM_GIT_COPY`](#cm_git_copy), [`CM_GIT_MERGE`](#cm_git_merge), [`CM_GIT_ABORT_MERGE`](#cm_git_abort_merge), [`CM_GIT_STASH`](#cm_git_stash), [`CM_GIT_UNSTASH`](#cm_git_unstash), [`CM_GIT_APPLY_STASH`](#cm_git_apply_stash), [`GIT_COMMANDS`](#git_commands), [`COMMAND_FEATURES`](#command_features), [`ACTION_FEATURES`](#action_features), [`AREAS`](#areas), [`area_title`](#area_title), [`when`](#when), [`where`](#where), [`DiffWindow`](#class-diffwindow), [`BlameView`](#class-blameview), [`BlameWindow`](#class-blamewindow), [`GitLogWindow`](#class-gitlogwindow), [`Row`](#class-row), [`GitTree`](#class-gittree), [`GitWindow`](#class-gitwindow), [`GitChangesWindow`](#class-gitchangeswindow), [`GitHistoryWindow`](#class-githistorywindow), [`GitBranchesWindow`](#class-gitbrancheswindow), [`MessageView`](#class-messageview), [`CommitDialog`](#class-commitdialog), [`GitMixin`](#class-gitmixin)

### `FEATURES`

`frozenset({'amend', 'blame', 'branches', 'discard', 'merge', 'new_branch', 'remote', 'stash'})`

### `CM_GIT_CHANGES`

`10268`

### `CM_GIT_HISTORY`

`10269`

### `CM_GIT_BRANCHES`

`10270`

### `CM_GIT_COMMIT`

`10271`

### `CM_GIT_PULL`

`10272`

### `CM_GIT_PUSH`

`10273`

### `CM_GIT_FETCH`

`10274`

### `CM_GIT_DIFF_FILE`

`10275`

### `CM_GIT_FILE_HISTORY`

`10276`

### `CM_GIT_BLAME`

`10277`

### `CM_GIT_STAGE`

`10278`

### `CM_GIT_STAGE_ALL`

`10279`

### `CM_GIT_UNSTAGE_ALL`

`10280`

### `CM_GIT_DISCARD`

`10281`

### `CM_GIT_OPEN`

`10282`

### `CM_GIT_AMEND`

`10283`

### `CM_GIT_SWITCH`

`10284`

### `CM_GIT_NEW_BRANCH`

`10285`

### `CM_GIT_DELETE_BRANCH`

`10286`

### `CM_GIT_DIFF`

`10287`

### `CM_GIT_COPY`

`10288`

### `CM_GIT_MERGE`

`10289`

### `CM_GIT_ABORT_MERGE`

`10290`

### `CM_GIT_STASH`

`10291`

### `CM_GIT_UNSTASH`

`10292`

### `CM_GIT_APPLY_STASH`

`10293`

### `GIT_COMMANDS`

`(10268, 10269, 10270, 10271, 10272, 10273, 10274, 10275, 10276, 10277)`

### `COMMAND_FEATURES`

`{10270: 'branches', 10272: 'remote', 10273: 'remote', 10274: 'remote', 10277: 'blame'}`

### `ACTION_FEATURES`

`dict (14 entries)`

### `AREAS`

`('conflicts', 'staged', 'changes', 'untracked')`

### `area_title`

```python
def area_title(area: str) -> str
```

### `when`

```python
def when(seconds: int) -> str
```

### `where`

```python
def where(status: git.Status) -> str
```

`main ↑1 ↓2`: the branch, then how far it is from its upstream.

### class `DiffWindow`

```python
class DiffWindow(TVWindow)
DiffWindow(title: str, text: str, number: int = 0)
```

A file's or a commit's diff. `key` is its title as it was made: a second diff of the same title replaces its text instead of opening another window.

- **`hint() -> str`**

### class `BlameView`

```python
class BlameView(CodeEditor)
BlameView()
```

The file's lines, each after the commit that last changed it; Enter shows that commit.

- **`action_commit() -> None`**

### class `BlameWindow`

```python
class BlameWindow(TVWindow)
BlameWindow(path: str, rows: list[git.BlameLine], line: int = 0, number: int = 0)
```

Git > Blame: who changed each line of a file last, and in which commit.

- **`show(rows: list[git.BlameLine]) -> None`**
- **`line_under_cursor() -> git.BlameLine | None`**
- **`hint() -> str`**

### class `GitLogWindow`

```python
class GitLogWindow(LogWindow)
GitLogWindow(number: int = 0)
```

What git said (read only; white on black, like Output).


### class `Row`

```python
class Row
Row(kind: str, key: str, item: object = None)
```

A row of a Git window: a group (an area, Local, a remote) or an item (a change, a commit, a branch).


### class `GitTree`

```python
class GitTree(FilteredTree, Tree, TVViewMixin)
GitTree(window: 'GitWindow', name: str)
```

The trees of the Git windows: the editor's colours, folds with the arrows.

- **`repaint() -> None`**
- **`filter_text_of(node) -> str`**
- **`action_space() -> None`**
- **`action_unfold() -> None`**
- **`action_fold() -> None`**
- **`find(key: str)`**
- **`put_bar(key: str | None) -> bool`**
- **`first_item()`**

### class `GitWindow`

```python
class GitWindow(TVWindow)
GitWindow(title: str, root: Path, number: int = 0)
```

A Git window: a tree at the left over the repository's state, a view at the right.

- **`features() -> frozenset[str]`**
- **`hint() -> str`**
- **`paint() -> None`**: The editor's colours on the panes (the state, the commit's details): they follow the theme.
- **`label_of(row: Row) -> Text`**
- **`filter_text_of(node) -> str`**
- **`show_state(*lines: str) -> None`**
- **`remember_folds() -> None`**
- **`put_bar(keep: str | None, fallback: str | None = None, first: bool = True) -> None`**: The bar back on the row `keep` (else on `fallback`, else, with `first`, on the first item), and the right pane on what is under it: when the bar lands on the line it was on, the tree tells nothing.
- **`focused_row(row: Row | None) -> None`**
- **`chosen(row: Row) -> None`**
- **`action_reload() -> None`**
- **`reload() -> None`**
- **`action_local_menu() -> None`**

### class `GitChangesWindow`

```python
class GitChangesWindow(GitWindow)
GitChangesWindow(root: Path, number: int = 0)
```

The files that changed, in their areas | the focused one's diff.

- **`hint() -> str`**
- **`label_of(row: Row) -> Text`**
- **`filter_text_of(node) -> str`**
- **`reload() -> None`**
- **`focused_row(row: Row | None) -> None`**
- **`show_diff(change: git.Change) -> None`**
- **`chosen(row: Row) -> None`**
- **`action_stage() -> None`**
- **`action_discard() -> None`**
- **`action_commit() -> None`**

### class `GitHistoryWindow`

```python
class GitHistoryWindow(GitWindow)
GitHistoryWindow(root: Path, path: str | None = None, number: int = 0)
```

The commits, with the graph, over the focused one.

- **`hint() -> str`**
- **`show_state(*lines: str) -> None`**
- **`label_of(row: Row) -> Text`**
- **`filter_text_of(node) -> str`**
- **`chosen_commit`** (property): The commit under the bar (read from the bar: its highlight may come later).
- **`reload() -> None`**
- **`focused_row(row: Row | None) -> None`**
- **`show_details(c: git.Commit) -> None`**
- **`chosen(row: Row) -> None`**

### class `GitBranchesWindow`

```python
class GitBranchesWindow(GitWindow)
GitBranchesWindow(root: Path, number: int = 0)
```

Local and remote branches, and the stashes | the focused one.

- **`branch`** (property): The branch under the bar (read from the bar: its highlight may come later).
- **`hint() -> str`**
- **`label_of(row: Row) -> Text`**
- **`filter_text_of(node) -> str`**
- **`reload() -> None`**
- **`focused_row(row: Row | None) -> None`**
- **`chosen(row: Row) -> None`**
- **`action_new_branch() -> None`**
- **`action_delete_branch() -> None`**

### class `MessageView`

```python
class MessageView(CodeEditor)
MessageView()
```

The commit's message: Enter starts a new line, Ctrl+Enter commits, Esc cancels the dialog.


### class `CommitDialog`

```python
class CommitDialog(TVDialog)
CommitDialog(status: git.Status, last_message: str = '', merging: bool = False, *, can_amend: bool = True)
```

The message (its first line, the summary), amend (when `can_amend`), and what goes in. Ctrl+Enter commits from inside the message, where Enter starts a new line.

- **`action_commit() -> None`**
- **`valid(command: Command) -> bool`**

### class `GitMixin`

```python
class GitMixin
```

The Git menu, its windows, the explorer's marks and the editors' gutter marks, mixed into a `DesktopApp`: `await self.git_command(command)` from a worker for the Git menu's commands, and `start_git_watch()` once the folder is open.

`GIT_FEATURES` is what is offered (a subset of `FEATURES`); `GIT_REFRESH` the seconds between two looks at the repository. The hooks below have defaults; an application overrides the ones that differ. `editors`, `open_file` and `editor_changed` defer to another mixin's (`ExplorerMixin`) when there is one.

- **`git_folder() -> Path | None`**: The folder whose repository the Git menu works on: the application's `folder` by default.
- **`editors() -> list`**: The editor windows (`path`, `editor`, `saved_text`, `dirty`): `EditorWindow` instances by default.
- **`async open_file(path: Path)`**: `path` in its editor, on top; the window, or None when it cannot be opened (said).
- **`git_border_window()`**: The window whose bottom border says the branch and what changed: the explorer's by default.
- **`explorer_tree()`**: The tree that shows git's marks (`set_git`): the explorer's by default.
- **`place_git_window(window: TVWindow) -> None`**: Put a new Git window (Changes, History, Branches, a diff, Blame) on the desktop.
- **`place_git_log(window: GitLogWindow) -> None`**: Put the new Git log window on the desktop (an application places it, along the bottom for example).
- **`show_git_status(state: git.Status | None) -> None`**: The repository's state changed: a status line can show it. By default the application's `update_status()`, when it has one.
- **`editor_changed(window) -> None`**: An editor's text changed (`EditorWindow` says so): its gutter marks again, once the keys pause.
- **`git_offers(feature: str) -> bool`**
- **`git_commands() -> list[int]`**: The Git menu's commands that are offered.
- **`git_menu_items() -> list[MenuItem | Separator]`**: The Git menu (for the application's menu bar): the commands that are offered.
- **`git_windows() -> list[GitWindow]`**
- **`git_log() -> GitLogWindow | None`**
- **`start_git_watch() -> None`**
- **`refresh_git_state() -> None`**
- **`git_editor_changed(editor) -> None`**: Typing: the gutter marks again, once the keys pause.
- **`git_status_changed(state: git.Status | None, root: Path | None = None) -> None`**: The repository's state: the explorer's marks and its window's border, and the status hook (`root` given: the state was read with the ignored files).
- **`async open_git(kind: type[GitWindow], **kwargs) -> GitWindow | None`**
- **`async git_command(command: int) -> bool`**: Run one of `GIT_COMMANDS` (from a worker): True when `command` is one of them, False for another, as the other mixins' dispatchers, so that an application chains them with `or`. A Git command that is not offered (`GIT_FEATURES`) does nothing, and is still Git's: True.
- **`git_blame_commit(win: BlameWindow) -> None`**
- **`on_diff_view_line_chosen(message: DiffView.LineChosen) -> None`**: Enter on a diff's line: the file, at that line.
- **`git_action(win: GitWindow | None, action: str) -> None`**: Do `action` on what is under `win`'s bar (`"menu"`: ask with its local menu), in a worker.
- **`git_menu(win: GitWindow) -> Menu`**: The local menu (Alt+F10) of a Git window: what can be done with what is under its bar, and what is offered.
- **`git_files_changed(paths: list[Path] | None) -> None`**: Files git changed on disk (`None`: maybe any, after a switch or a pull): the explorer, and the editors that show them, read again when they have no unsaved changes (those are named instead).
