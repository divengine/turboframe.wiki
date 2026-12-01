# The Explorer

`turboframe.ui.explorer` is a project tree in a Turbo Vision window: folders and files, git's marks, the files' own members (classes, functions) unfolded under them, a filter you type into, and the file operations of a desktop.

```python
from turboframe.ui.app import DesktopApp
from turboframe.ui.explorer import ExplorerMixin

class Workbench(ExplorerMixin, DesktopApp):
    def __init__(self, folder):
        super().__init__()
        self.folder = folder

    def on_mount(self) -> None:
        self.call_after_refresh(self.show_explorer)
```

## What the user does

| Key | |
|---|---|
| Enter, double click | open a file; a folder opens and closes |
| Right, Left, Space | unfold, fold, toggle (a folder, or a file's members) |
| Ins, F7 | a new file, a new folder (subfolders are created too) |
| F2, Del | rename, delete (never the open folder; unsaved editors are named first) |
| Ctrl+X, Ctrl+C, Ctrl+V, Esc | cut, copy, paste in the folder under the bar, forget what was cut |
| Alt+F10, right click | the local menu, with Move to... |
| Ctrl+R | read the folder again |
| typing | filter, also in folders never opened |

Dragging a file or a folder onto a folder moves it, after asking. Editors follow a renamed or moved file.

## What changes outside

With the `watch` extra (see [[Files]]), the tree follows what other programs do in the folders it shows open: an entry created, deleted, renamed or moved appears at once, and the bar, the scroll and the filter stay where they were. Without watchdog, or with `watcher_factory = None`, Ctrl+R reads a folder again.

## Your application's parts

The tree's hooks, in a subclass named by your window (`ExplorerWindow.TREE`):

| Hook | Default |
|---|---|
| `unfolds(path)`, `members(path, text)` | no members; return your outline's symbols (any object with `children`) |
| `member_label(member)` | the member's `label` or `text` |
| `folder_mark(path)` | none (a package's mark, a module's version) |
| `HIDDEN_NAMES`, `HIDDEN_SUFFIXES` | version control, caches, virtual environments, compiled Python |
| `GIT_COLOURS` | git's status letters in the palette's colours |
| `watcher_factory` | `turboframe.watch.FolderWatcher` when watchdog is installed |

The mixin's hooks, on your application:

| Hook | Default |
|---|---|
| `folder` | the open folder |
| `editors()`, `open_file(path)` (async), `discard_editor(window)` | the desktop's `EditorWindow`s (see [[The Editor]]) |
| `go_to_member(window, member)` | selects the member's `start` to `end` offsets |
| `paths_moved(old, new)` | editors follow; extend it with `super()` for what else follows a file |
| `extra_local_items(tree)`, `extra_local_action(tree, command)` | your own local menu items |
| `after_tree_action(tree, action)`, `explorer_cursor_moved(tree)` | nothing |

`turboframe.ui.localmenu.LocalMenu` is the local menu itself, for any window: it answers with the command of the item chosen.

API: [[`turboframe.ui.explorer`|API-turboframe.ui.explorer]], [[`turboframe.ui.localmenu`|API-turboframe.ui.localmenu]].
