# Git and Diffs

## The git service

`turboframe.git` runs the system's git, as a person would in a terminal. It reads what git prints in its machine formats (`status --porcelain=v2`, `log` with separators, `for-each-ref`, `blame --porcelain`) into plain dataclasses, and lets git make every change, with its output line by line. It never asks anything: prompts are off (`quiet_env()`), and git runs in a session of its own, so ssh cannot ask for a passphrase on your screen. A remote that needs one fails and says so, and an ssh agent or a credential helper answers for you.

```python
from turboframe import git

root = git.find_root(Path.cwd())             # the folder with .git, without running git
status = await git.status(root)
print(status.branch, status.ahead, status.behind)
for change in status.changes:                # Change(area, path, code, orig)
    print(change.area, change.code, change.path)   # area: staged, changes, untracked or conflicts
text = await git.diff_of(root, status.changes[0])
```

| Reading | |
|---|---|
| `status(root, ignored=False)` | `Status`: branch, upstream, ahead, behind, changes |
| `log(root, limit=400, path=None)` | `Commit`s, with the graph |
| `details(root, oid)` | a commit's message and files |
| `blame(root, path)` | `BlameLine`s: who changed each line |
| `diff_of(root, change)`, `diff_of_commit(root, oid)`, `head_text(root, path)` | diffs and the last committed text |
| `branches(root)`, `remotes(root)`, `stashes(root)` | |
| `parse_diff(text)` | a diff as `DiffFile`s, `Hunk`s and numbered `DiffLine`s |

| Changing | |
|---|---|
| `stage`, `unstage`, `discard` | the index and the working tree |
| `commit(root, message, amend=False, on_line=None)` | its hooks' output to `on_line` |
| `switch`, `create_branch`, `delete_branch` | |
| `fetch(root)`, `pull(root)`, `push(root, status)` | with `on_line` and `on_progress`, as `process.run` |
| `merge`, `abort_merge`, `merging`, `stash`, `unstash`, `drop_stash` | |

A failure raises `GitError` with git's own message.

## The diff viewer

`DiffView` (`turboframe.ui.diffview`) draws a diff as a code review shows it. Each file sits under a bar with its path and `+N -M`. Each hunk has a row saying where it starts and which function it is in. Each line has its old and new numbers, on red (removed), green (added) or the editor's colour, and inside a changed line the words that changed are in a stronger shade.

| Unified | Side by side |
|---|---|
| ![Unified](images/diff.png) | ![Side by side](images/diff-side-by-side.png) |

Keys: Up, Down, PgUp, PgDn, Home, End; Left and Right scroll sideways; N and P go to the next and previous hunk; S switches between unified and side by side; Enter posts `DiffView.LineChosen(path, line)`.

```python
view = DiffView()
view.show(diff_text)                       # a diff
view.show(file_text, conflict=True)        # a file in conflict: git's markers, ours, theirs
view.show_message("Nothing to compare.")
```

Two class attributes connect it to your application, once:

- `DiffView.store = settings` keeps the side-by-side choice (`load()` and `save()`, as for [[Histories]]).
- `DiffView.syntax = fn` gives the code your editor's colours: `fn(path, text)` returns, per line, `(start, end, token kind)`. `highlight_spans(text_area, text)` reads them from a Textual `TextArea` with a language.

API: [[`turboframe.git`|API-turboframe.git]], [[`turboframe.ui.diffview`|API-turboframe.ui.diffview]].
