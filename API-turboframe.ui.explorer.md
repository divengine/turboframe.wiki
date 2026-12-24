# `turboframe.ui.explorer`

Source: [turboframe/ui/explorer.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/ui/explorer.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

The file explorer: the open folder as a tree, its file operations, and files that unfold into their members.

`ExplorerTree` is a Textual `DirectoryTree` in Turbo Vision's style:

- Enter (or a double click) on a file opens it; on a folder, opens or closes it. A click puts the bar on a file.
- Right (or Space, or a click on the arrow) unfolds a folder, or a file that has members (its classes, methods,
  headings: the application says which); Left folds it, or goes up. Enter on a member opens its file there.
- Typing filters the tree (Backspace, Esc), in the whole folder: folders never opened are read for a match.
- Ins new file, F7 new folder, F2 rename, Del delete, Ctrl+X / Ctrl+C / Ctrl+V cut, copy, paste, Ctrl+R refresh,
  Alt+F10 or a right click the local menu (`turboframe.ui.localmenu`). A file or a folder dragged onto a
  folder moves there, after asking.
- The folders shown open are watched for changes made outside the application (`turboframe.watch`, with
  watchdog): only a folder whose entries changed is read again, and the bar and the scroll stay where they were.
- Git's state of each file (`set_git`, from `turboframe.git.marks`) is drawn beside its name.

What a file unfolds into is the application's: an `ExplorerTree` subclass says which files unfold (`unfolds`), their members (`members`), a member's label (`member_label`), a folder's mark (`folder_mark`), the names it hides (`HIDDEN_NAMES`, `HIDDEN_SUFFIXES`) and what watches the folders (`watcher_factory`). A member is any object with `children` (its own members) and, to be told apart when the file is read again, a `key`; the default `go_to_member` selects its `start` to `end` offsets.

`ExplorerWindow` holds the tree (`TREE`, the class). `ExplorerMixin` is the application's side: it does the operations the tree asks for, and nothing is created, moved or deleted outside the open folder; open editors follow a renamed or moved file, and a file with unsaved changes is never replaced or closed by an operation. Its hooks (the folder, the editors, opening a file...) have defaults for `turboframe.ui.editor`.

## Contents

[`CM_TREE_OPEN`](#cm_tree_open), [`CM_TREE_NEW_FILE`](#cm_tree_new_file), [`CM_TREE_NEW_FOLDER`](#cm_tree_new_folder), [`CM_TREE_RENAME`](#cm_tree_rename), [`CM_TREE_DELETE`](#cm_tree_delete), [`CM_TREE_REFRESH`](#cm_tree_refresh), [`CM_TREE_CUT`](#cm_tree_cut), [`CM_TREE_COPY`](#cm_tree_copy), [`CM_TREE_PASTE`](#cm_tree_paste), [`CM_TREE_MOVE`](#cm_tree_move), [`LOCAL_ACTIONS`](#local_actions), [`TREE_HINT`](#tree_hint), [`MEMBERS_MAX_BYTES`](#members_max_bytes), [`GIT_COLOURS`](#git_colours), [`FileEntry`](#class-fileentry), [`MemberEntry`](#class-memberentry), [`shown_entries`](#shown_entries), [`disk_entries`](#disk_entries), [`find_in_tree`](#find_in_tree), [`default_watcher_factory`](#default_watcher_factory), [`ExplorerTree`](#class-explorertree), [`ProjectTree`](#class-projecttree), [`ExplorerWindow`](#class-explorerwindow), [`local_menu`](#local_menu), [`bad_name`](#bad_name), [`ExplorerMixin`](#class-explorermixin)

### `CM_TREE_OPEN`

`10258`

### `CM_TREE_NEW_FILE`

`10259`

### `CM_TREE_NEW_FOLDER`

`10260`

### `CM_TREE_RENAME`

`10261`

### `CM_TREE_DELETE`

`10262`

### `CM_TREE_REFRESH`

`10263`

### `CM_TREE_CUT`

`10264`

### `CM_TREE_COPY`

`10265`

### `CM_TREE_PASTE`

`10266`

### `CM_TREE_MOVE`

`10267`

### `LOCAL_ACTIONS`

`dict (10 entries)`

### `TREE_HINT`

`'Ins new file · F7 folder · F2 rename · Del delete · Alt+F10 menu'`

### `MEMBERS_MAX_BYTES`

`2000000`

### `GIT_COLOURS`

`dict (8 entries)`

### class `FileEntry`

```python
class FileEntry(DirEntry)
FileEntry(path: Path, loaded: bool = False)
```

A file the explorer can unfold into its members.


### class `MemberEntry`

```python
class MemberEntry(DirEntry)
MemberEntry(path: Path, loaded: bool = False, member: Any = None)
```

A part of a file (a class, a method, a heading...): `path` is the file.


### `shown_entries`

```python
def shown_entries(node) -> frozenset[tuple[str, bool]]
```

What a folder's node shows, as (name, is a folder) pairs: read on the UI thread, a snapshot.

### `disk_entries`

```python
def disk_entries(folder: Path, shown: Callable[[Path], bool]) -> frozenset[tuple[str, bool]] | None
```

What `folder` holds as the tree would show it (`shown`: the entries it keeps), or None when it is gone or unreadable. Disk only, nothing of the UI: it runs in a worker thread.

### `find_in_tree`

```python
def find_in_tree(root: Path, query: str, shown: Callable[[Path], bool], limit: int = 300, budget: int = 50000) -> list[Path]
```

The files and folders under `root` whose name holds `query` (case ignored), as the tree shows them (`shown`): at most `limit`, after looking at `budget` entries at most.

### `default_watcher_factory`

```python
def default_watcher_factory()
```

`turboframe.watch.FolderWatcher` when watchdog is installed (the `watch` extra), else None.

### class `ExplorerTree`

```python
class ExplorerTree(FilteredTree, DirectoryTree, TVViewMixin)
ExplorerTree(path: str | Path, *, icons: str = 'plain', **kwargs)
```

The open folder: Ins new file, F7 new folder, F2 rename, Del delete, Ctrl+R refresh, Alt+F10 (or a right click) the local menu; Ctrl+X cuts, Ctrl+C copies, Ctrl+V pastes in the folder under the bar, Esc forgets what was cut; a file or a folder dragged onto a folder moves there (the application asks first).

The application's parts are hooks: `unfolds`, `members`, `member_label`, `folder_mark`, `forget_folder_marks`, `HIDDEN_NAMES`, `HIDDEN_SUFFIXES` and `watcher_factory` (a callable taking `on_change` and `on_error`, as `FolderWatcher`; None: the folders are not watched, Ctrl+R refreshes).

- **`PATH(value: Any = '.') -> Path | WorkspacePath`**: A component's path: `Path(value)` natively; hosted, the virtual path (a relative one is from `/`).
- **`shown(cls, path: Path) -> bool`**: The tree shows `path` (`HIDDEN_NAMES` and `HIDDEN_SUFFIXES` are left out). Called from threads too: it looks at the name only.
- **`unfolds(path: Path) -> bool`**: `path` (a file) unfolds into its members. None does by default.
- **`members(path: Path, text: str) -> list`**: The members of `path`, whose text (from its editor, unsaved changes included, or from the disk) is `text`. None by default.
- **`member_label(member: Any) -> Text`**: A member's row: its `label` (or `text`) by default.
- **`folder_mark(path: Path) -> Text | str | None`**: What follows a folder's name (an addon's version, for example), or None. None by default.
- **`forget_folder_marks() -> None`**: The tree is read again: marks kept for folders may be stale.
- **`member_text(path: Path) -> str | None`**: The text whose members `path` unfolds into: its editor's (`app.editors()`), else the file's when it is text of at most `MEMBERS_MAX_BYTES` (None: no members).
- **`hint() -> str`**: The status line's text while the tree has the focus.
- **`stop_watching() -> None`**
- **`watched_folders() -> list[Path]`**: The folder and each folder shown open, shallow ones first (they come first under the limit): what is watched, each alone. Closed folders are read when they open.
- **`watch_update() -> None`**: The watched folders follow the open ones (after the tree changed: once per refresh).
- **`set_clipboard(path: Path | None, cut: bool = False) -> None`**: What Ctrl+V pastes (None: nothing); a cut one is drawn dim.
- **`set_icons(mode: str) -> None`**: `turboframe.ui.icons.PLAIN` or `MARKS` (a file's mark where a folder has its arrow).
- **`set_git(files: dict[Path, str], folders: set[Path], ignored: set[Path]) -> None`**: What git says of the files (`turboframe.git.marks`): drawn beside their names.
- **`filter_paths(paths)`**
- **`filter_text_of(node) -> str`**
- **`move_cursor(node, animate: bool = False) -> None`**
- **`fill_members(node) -> None`**: The members of the file of `node` (`member_text`, then `members`); those unfolded stay so.
- **`refresh_members(path: Path | None) -> None`**: `path` changed (saved, or edited in its editor): every unfolded node of it shows its members as they are now.
- **`action_unfold() -> None`**: Right: a folder or a file opens (its files, its members); on an open one, to its first.
- **`action_fold() -> None`**: Left: an open folder or file closes; on anything else, to what holds it.
- **`action_toggle_node() -> None`**: Space: a folder or a file that unfolds opens or closes.
- **`member`** (property): The member under the bar, if the bar is on one.
- **`apply_filter() -> None`**
- **`action_request(action: str) -> None`**
- **`drop_target(x: float, y: float)`**: The folder node a drag let go at (x, y) would go into, or None (outside, where it already is, or inside the folder dragged).
- **`cursor_screen_at() -> tuple[int, int]`**
- **`target_folder`** (property): Where new files go: the folder under the bar, or the folder of the file under it.
- **`reload_node(node) -> AwaitComplete`**: Textual's, unless the tree has gone (its window closed, the application quitting) before or while it reloads: a move, a paste or a rename still at work then has nothing left to show.
- **`async reveal(path: Path) -> None`**: Reload the folders on the way to `path` and put the bar on it.

A reload that just ended may still have its folders queued for the tree's loader, which fills them again (new nodes): the node found then hangs from nothing. It is looked for again once the loader is done; and once it is done, the bar must still be there (the loader may fill a folder again after the bar was put in it). For a few seconds: a busy machine takes its time.

### class `ProjectTree`

```python
class ProjectTree(FilteredTree, DirectoryTree, TVViewMixin)
ProjectTree(path: str | Path, *, icons: str = 'plain', **kwargs)
```

The open folder: Ins new file, F7 new folder, F2 rename, Del delete, Ctrl+R refresh, Alt+F10 (or a right click) the local menu; Ctrl+X cuts, Ctrl+C copies, Ctrl+V pastes in the folder under the bar, Esc forgets what was cut; a file or a folder dragged onto a folder moves there (the application asks first).

The application's parts are hooks: `unfolds`, `members`, `member_label`, `folder_mark`, `forget_folder_marks`, `HIDDEN_NAMES`, `HIDDEN_SUFFIXES` and `watcher_factory` (a callable taking `on_change` and `on_error`, as `FolderWatcher`; None: the folders are not watched, Ctrl+R refreshes).

- **`PATH(value: Any = '.') -> Path | WorkspacePath`**: A component's path: `Path(value)` natively; hosted, the virtual path (a relative one is from `/`).
- **`shown(cls, path: Path) -> bool`**: The tree shows `path` (`HIDDEN_NAMES` and `HIDDEN_SUFFIXES` are left out). Called from threads too: it looks at the name only.
- **`unfolds(path: Path) -> bool`**: `path` (a file) unfolds into its members. None does by default.
- **`members(path: Path, text: str) -> list`**: The members of `path`, whose text (from its editor, unsaved changes included, or from the disk) is `text`. None by default.
- **`member_label(member: Any) -> Text`**: A member's row: its `label` (or `text`) by default.
- **`folder_mark(path: Path) -> Text | str | None`**: What follows a folder's name (an addon's version, for example), or None. None by default.
- **`forget_folder_marks() -> None`**: The tree is read again: marks kept for folders may be stale.
- **`member_text(path: Path) -> str | None`**: The text whose members `path` unfolds into: its editor's (`app.editors()`), else the file's when it is text of at most `MEMBERS_MAX_BYTES` (None: no members).
- **`hint() -> str`**: The status line's text while the tree has the focus.
- **`stop_watching() -> None`**
- **`watched_folders() -> list[Path]`**: The folder and each folder shown open, shallow ones first (they come first under the limit): what is watched, each alone. Closed folders are read when they open.
- **`watch_update() -> None`**: The watched folders follow the open ones (after the tree changed: once per refresh).
- **`set_clipboard(path: Path | None, cut: bool = False) -> None`**: What Ctrl+V pastes (None: nothing); a cut one is drawn dim.
- **`set_icons(mode: str) -> None`**: `turboframe.ui.icons.PLAIN` or `MARKS` (a file's mark where a folder has its arrow).
- **`set_git(files: dict[Path, str], folders: set[Path], ignored: set[Path]) -> None`**: What git says of the files (`turboframe.git.marks`): drawn beside their names.
- **`filter_paths(paths)`**
- **`filter_text_of(node) -> str`**
- **`move_cursor(node, animate: bool = False) -> None`**
- **`fill_members(node) -> None`**: The members of the file of `node` (`member_text`, then `members`); those unfolded stay so.
- **`refresh_members(path: Path | None) -> None`**: `path` changed (saved, or edited in its editor): every unfolded node of it shows its members as they are now.
- **`action_unfold() -> None`**: Right: a folder or a file opens (its files, its members); on an open one, to its first.
- **`action_fold() -> None`**: Left: an open folder or file closes; on anything else, to what holds it.
- **`action_toggle_node() -> None`**: Space: a folder or a file that unfolds opens or closes.
- **`member`** (property): The member under the bar, if the bar is on one.
- **`apply_filter() -> None`**
- **`action_request(action: str) -> None`**
- **`drop_target(x: float, y: float)`**: The folder node a drag let go at (x, y) would go into, or None (outside, where it already is, or inside the folder dragged).
- **`cursor_screen_at() -> tuple[int, int]`**
- **`target_folder`** (property): Where new files go: the folder under the bar, or the folder of the file under it.
- **`reload_node(node) -> AwaitComplete`**: Textual's, unless the tree has gone (its window closed, the application quitting) before or while it reloads: a move, a paste or a rename still at work then has nothing left to show.
- **`async reveal(path: Path) -> None`**: Reload the folders on the way to `path` and put the bar on it.

A reload that just ended may still have its folders queued for the tree's loader, which fills them again (new nodes): the node found then hangs from nothing. It is looked for again once the loader is done; and once it is done, the bar must still be there (the loader may fill a folder again after the bar was put in it). For a few seconds: a busy machine takes its time.

### class `ExplorerWindow`

```python
class ExplorerWindow(TVWindow)
ExplorerWindow(root: Path, *, icons: str = 'plain', number: int = 0)
```

The open folder's tree (`TREE`, an application's `ExplorerTree`), in a window that moves, grows and zooms; Window > Tile leaves it out (it arranges the editors). Its close icon asks the application, `request_close(window)`, when it has that.


### `local_menu`

```python
def local_menu(has_selection: bool, can_paste: bool = False, extra: list[MenuItem | Separator] | None = None) -> Menu
```

The explorer's local menu; `extra`: an application's own items, after a separator.

### `bad_name`

```python
def bad_name(name: str, *, up: bool = False) -> str | None
```

Why `name` cannot be made (None: it can); `up`: `..` is fine (the caller checks that the result stays in the folder).

### class `ExplorerMixin`

```python
class ExplorerMixin
```

The explorer's file operations, mixed into a `DesktopApp`.

The application's parts are hooks with defaults: `folder` (the open folder), `editors()`, `open_file(path)` (async), `discard_editor(window)`, `explorer_window()`, `go_to_member(window, member)`, `paths_moved(old, new)` (extend it with `super()`: what else follows a moved file), `extra_local_items(tree)` and `extra_local_action(tree, command)` (the application's own local menu items), `after_tree_action(tree, action)` and `explorer_cursor_moved(tree)`. `EXPLORER` is the window's class and `NEW_FILE_EXAMPLE` the path the New file dialog shows as an example.

- **`editors() -> list[EditorWindow]`**: The editor windows (the files open): `EditorWindow` instances by default. Defers to another mixin's (`turboframe.ui.editing.EditorMixin`) when there is one.
- **`explorer_window() -> ExplorerWindow | None`**
- **`show_explorer(*, focus: bool = True) -> ExplorerWindow | None`**: The explorer of `folder`, opened if it is not (None without a folder), on top.
- **`async open_file(path: Path) -> EditorWindow | None`**: `path` in its editor (opened if it is not), on top; None when it cannot be opened (said). Defers to another mixin's (`EditorMixin`) when there is one.
- **`discard_editor(window: EditorWindow) -> None`**: Close `window` without asking (its file was deleted or replaced, and it held no changes). Defers to another mixin's (`EditorMixin`) when there is one.
- **`go_to_member(window: EditorWindow, member: Any) -> None`**: Select `member` in `window`: its `start` to `end` offsets in the text by default.
- **`paths_moved(old: Path, new: Path) -> None`**: A file or a folder was renamed or moved: the editors of it, or of what it holds, follow.
- **`extra_local_items(tree: ExplorerTree) -> list[MenuItem | Separator]`**: The application's own items for the local menu (with commands of its own), shown after the explorer's.
- **`async extra_local_action(tree: ExplorerTree, command: int) -> None`**: One of `extra_local_items` was chosen.
- **`after_tree_action(tree: ExplorerTree, action: str) -> None`**: An operation of the tree ended (the files may have changed).
- **`explorer_cursor_moved(tree: ExplorerTree) -> None`**: The bar moved in the tree (a status line can show `tree.hint()`).
- **`tree_action(tree: ExplorerTree, action: str, at: tuple[int, int] | None = None) -> None`**
- **`relative_name(path: Path) -> str`**: `path` as the dialogs name it: relative to the folder, with `/` (`.` for the folder itself).
- **`in_folder(path: Path) -> bool`**: `path` is the open folder or inside it (`..` resolved, links followed where they exist).
- **`async create_entry(tree: ExplorerTree, *, folder: bool) -> Path | None`**
- **`async rename_entry(tree: ExplorerTree) -> Path | None`**
- **`copy_name(target: Path) -> Path`**: `notes copy.txt`, `notes copy 2.txt`... (a copy in its own folder).
- **`async transfer(tree: ExplorerTree, source: Path, folder: Path, *, copy: bool) -> Path | None`**: Move (or copy) `source` into `folder`: what follows a moved file follows it (`paths_moved`). Asks before replacing a file; a folder is never merged into another, nor put inside itself.
- **`async paste_entry(tree: ExplorerTree) -> Path | None`**: Ctrl+V: what was cut goes to the folder under the bar (what was copied, a copy of it).
- **`async move_entry(tree: ExplorerTree) -> Path | None`**: Move to...: the folder typed (from the open folder's) or chosen with Browse.
- **`drop_entry(tree: ExplorerTree, source: Path, folder: Path) -> Path | None`**: A drag let go on a folder: asked first (a drag in a terminal is easy to slip).
- **`async delete_entry(tree: ExplorerTree) -> bool`**: Del: after asking (and saying which windows hold unsaved changes to it); never the open folder.
