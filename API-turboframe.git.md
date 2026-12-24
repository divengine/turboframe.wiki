# `turboframe.git`

Source: [turboframe/git.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/git.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

Git for a project (UI-independent): what changed, the history, the branches, and git's own commands.

An application runs the `git` of the system for everything, as a person would in a terminal: it reads what git prints in its machine formats (`status --porcelain=v2`, `for-each-ref`, `log` with separators) and lets git do every change (`add`, `commit`, `switch`, `pull`, `push`...), with its output line by line.

git never asks anything here: there is no terminal to answer it. Its own prompts are off (`GIT_TERMINAL_PROMPT=0`) and, on Linux and macOS, it runs in a session of its own, so ssh cannot ask for a passphrase on the application's screen: a remote that needs one fails and says so (an ssh agent or a credential helper answers for you).

## Contents

[`MAX_DIFF_LINES`](#max_diff_lines), [`SEP`](#sep), [`REC`](#rec), [`lines`](#lines), [`GitError`](#class-giterror), [`program`](#program), [`find_root`](#find_root), [`Result`](#class-result), [`BASE`](#base), [`run`](#run), [`capture`](#capture), [`must`](#must), [`Change`](#class-change), [`Status`](#class-status), [`parse_status`](#parse_status), [`status`](#status), [`marks`](#marks), [`Commit`](#class-commit), [`LOG_FORMAT`](#log_format), [`parse_log`](#parse_log), [`log`](#log), [`Details`](#class-details), [`details`](#details), [`BlameLine`](#class-blameline), [`parse_blame`](#parse_blame), [`blame`](#blame), [`diff_of`](#diff_of), [`diff_of_commit`](#diff_of_commit), [`head_text`](#head_text), [`line_changes`](#line_changes), [`new_file_diff`](#new_file_diff), [`DiffLine`](#class-diffline), [`Hunk`](#class-hunk), [`DiffFile`](#class-difffile), [`Diff`](#class-diff), [`parse_diff`](#parse_diff), [`changed_spans`](#changed_spans), [`pairs`](#pairs), [`HUNK`](#hunk), [`META`](#meta), [`diff_kinds`](#diff_kinds), [`Branch`](#class-branch), [`BRANCH_FORMAT`](#branch_format), [`parse_branches`](#parse_branches), [`branches`](#branches), [`remotes`](#remotes), [`has_commits`](#has_commits), [`stage`](#stage), [`unstage`](#unstage), [`discard`](#discard), [`commit`](#commit), [`last_message`](#last_message), [`switch`](#switch), [`create_branch`](#create_branch), [`delete_branch`](#delete_branch), [`valid_branch_name`](#valid_branch_name), [`fetch`](#fetch), [`pull`](#pull), [`push`](#push), [`merging`](#merging), [`merge_message`](#merge_message), [`merge`](#merge), [`abort_merge`](#abort_merge), [`conflict_kinds`](#conflict_kinds), [`Stash`](#class-stash), [`parse_stashes`](#parse_stashes), [`stashes`](#stashes), [`stash`](#stash), [`unstash`](#unstash), [`drop_stash`](#drop_stash)

### `MAX_DIFF_LINES`

`20000`

### `SEP`

`'\x1f'`

### `REC`

`'\x1e'`

### `lines`

```python
def lines(text: str) -> list[str]
```

The lines of git's output: only ends one (str.splitlines() also cuts at the separators).

### class `GitError`

```python
class GitError(RuntimeError)
```

git could not do it (not found, or it failed: the message is git's).


### `program`

```python
def program() -> str | None
```

The git command, or None when it is not installed, or in a hosted session (the git commands are then hidden, as without git): git works on the computer's paths, and a hosted session's components on the workspace's (`turboframe.workspace`); the console, when the server allows programs, has git.

### `find_root`

```python
def find_root(path: Path) -> Path | None
```

The repository holding `path` (the folder with `.git`), or None. Without running git.

### class `Result`

```python
class Result
Result(code: int, output: str)
```


### `BASE`

`['-c', 'core.quotepath=false', '-c', 'color.ui=false', '--no-pager']`

### `run`

```python
async def run(args: list[str], cwd: Path, on_line: Callable[[str], None] | None = None, on_progress: Callable[[str], None] | None = None, stdin: str | None = None, timeout: float | None = None) -> Result
```

`git args` in `cwd`. Its output (both streams) goes line by line to `on_line`; the lines git rewrites in place (`Receiving objects: 45%`) go to `on_progress`. Cancelling the task stops git.

### `capture`

```python
async def capture(args: list[str], cwd: Path, timeout: float = 60.0) -> str
```

What `git args` prints; GitError (with git's message) when it fails.

### `must`

```python
async def must(args: list[str], cwd: Path, stdin: str | None = None) -> str
```

Run a change (`add`, `switch`...): GitError with git's message when it fails.

### class `Change`

```python
class Change
Change(area: str, path: str, code: str, orig: str = '')
```

A file in one of the areas: `staged` (in the index), `changes` (the working tree), `untracked` or `conflicts`. `code`: git's letter (M, A, D, R, C, T, U, ?).


### class `Status`

```python
class Status
Status(branch: str = '', oid: str = '', upstream: str = '', ahead: int = 0, behind: int = 0, changes: list[Change] = <factory>, ignored: list[str] = <factory>)
```

Status(branch: 'str' = '', oid: 'str' = '', upstream: 'str' = '', ahead: 'int' = 0, behind: 'int' = 0, changes: 'list[Change]' = <factory>, ignored: 'list[str]' = <factory>)

- **`area(name: str) -> list[Change]`**

### `parse_status`

```python
def parse_status(text: str) -> Status
```

`git status --porcelain=v2 --branch -z`.

### `status`

```python
async def status(root: Path, ignored: bool = False) -> Status
```

What changed; with `ignored`, also what .gitignore leaves out (a whole ignored folder is one entry, `vendor/`).

### `marks`

```python
def marks(status: Status, root: Path) -> tuple[dict[Path, str], set[Path], set[Path]]
```

For the project window: each changed file's letter (a conflict first, then the working tree's, then the index's), the folders that hold changes, the ignored paths.

### class `Commit`

```python
class Commit
Commit(graph: str, oid: str = '', short: str = '', parents: tuple[str, ...] = (), author: str = '', email: str = '', time: int = 0, refs: tuple[str, ...] = (), subject: str = '')
```

A row of the log: the graph's drawing at its left, then the commit (none on a row that only carries the graph's lines on).


### `LOG_FORMAT`

`'\x1e%H\x1f%h\x1f%P\x1f%an\x1f%ae\x1f%at\x1f%D\x1f%s'`

### `parse_log`

```python
def parse_log(text: str) -> list[Commit]
```

`git log --graph --format=LOG_FORMAT`.

### `log`

```python
async def log(root: Path, limit: int = 400, path: str | None = None, everything: bool = True) -> list[Commit]
```

The history, newest first, with its graph: every branch and tag (`everything`) or the current one; only the commits that touched `path` when it is given (following its renames).

### class `Details`

```python
class Details
Details(message: str, committer: str, committed: int, files: list[tuple[str, str]])
```

Details(message: 'str', committer: 'str', committed: 'int', files: 'list[tuple[str, str]]')


### `details`

```python
async def details(root: Path, oid: str) -> Details
```

### class `BlameLine`

```python
class BlameLine
BlameLine(oid: str, author: str, time: int, summary: str, text: str)
```

A line of a file and the commit that last changed it (`oid` all zeros: not committed yet).


### `parse_blame`

```python
def parse_blame(text: str) -> list[BlameLine]
```

`git blame --porcelain`: a header per line, the commit's details the first time it comes.

### `blame`

```python
async def blame(root: Path, path: str, contents: str | None = None) -> list[BlameLine]
```

Who changed each line last; with `contents` (an editor's unsaved text), of that text.

### `diff_of`

```python
async def diff_of(root: Path, change: Change) -> str
```

What changed in a file: the index against HEAD (staged), the working tree against the index (changes, conflicts), or the whole new file (untracked).

### `diff_of_commit`

```python
async def diff_of_commit(root: Path, oid: str, path: str | None = None) -> str
```

A commit: its header, the files it changed and their diff (a merge: against its first parent).

### `head_text`

```python
async def head_text(root: Path, path: str) -> str | None
```

The file as the last commit has it (None: not in it, or no commit yet).

### `line_changes`

```python
def line_changes(old: str, new: str) -> dict[int, str]
```

The rows of `new` (0-based) that differ from `old`: `add` (new lines), `mod` (changed ones) and `del` (lines were removed just before this row; after the last row, on the last one).

### `new_file_diff`

```python
def new_file_diff(root: Path, path: str) -> str
```

The diff git would show for a new file (`git diff` does not show untracked ones).

### class `DiffLine`

```python
class DiffLine
DiffLine(kind: str, text: str, old: int | None = None, new: int | None = None)
```

DiffLine(kind: 'str', text: 'str', old: 'int | None' = None, new: 'int | None' = None)


### class `Hunk`

```python
class Hunk
Hunk(header: str, old_start: int, new_start: int, lines: list[DiffLine] = <factory>)
```

Hunk(header: 'str', old_start: 'int', new_start: 'int', lines: 'list[DiffLine]' = <factory>)


### class `DiffFile`

```python
class DiffFile
DiffFile(old_path: str, new_path: str, status: str = 'modified', hunks: list[Hunk] = <factory>)
```

DiffFile(old_path: 'str', new_path: 'str', status: 'str' = 'modified', hunks: 'list[Hunk]' = <factory>)


### class `Diff`

```python
class Diff
Diff(preamble: list[str], files: list[DiffFile])
```

Diff(preamble: 'list[str]', files: 'list[DiffFile]')


### `parse_diff`

```python
def parse_diff(text: str) -> Diff
```

git's unified diff (`diff`, `show`) as files, hunks and numbered lines.

### `changed_spans`

```python
def changed_spans(old: str, new: str) -> tuple[list[tuple[int, int]], list[tuple[int, int]]]
```

Where two versions of a line differ, word by word: (spans in `old`, spans in `new`).

### `pairs`

```python
def pairs(hunk: Hunk) -> list[tuple[DiffLine | None, DiffLine | None]]
```

The hunk side by side: context on both sides; a run of removed lines next to the run of added ones that replaced them, one with one; the rest beside nothing.

### `HUNK`

`re.compile('^@@+ -(\\d+)(?:,(\\d+))? .*?\\+(\\d+)(?:,(\\d+))? @@')`

### `META`

`tuple (21 entries)`

### `diff_kinds`

```python
def diff_kinds(text: str) -> list[str]
```

What each line of a diff is: `add`, `del`, `hunk`, `meta` (headers) or `""` (context, a commit's message, the stat). Inside a hunk the counts in its `@@` say where it ends, so a removed line that reads `-- x` is not taken for a header.

### class `Branch`

```python
class Branch
Branch(name: str, remote: bool, current: bool = False, upstream: str = '', track: str = '', short: str = '', time: int = 0, subject: str = '')
```

Branch(name: 'str', remote: 'bool', current: 'bool' = False, upstream: 'str' = '', track: 'str' = '', short: 'str' = '', time: 'int' = 0, subject: 'str' = '')


### `BRANCH_FORMAT`

`str (169 entries)`

### `parse_branches`

```python
def parse_branches(text: str) -> list[Branch]
```

### `branches`

```python
async def branches(root: Path) -> list[Branch]
```

### `remotes`

```python
async def remotes(root: Path) -> list[str]
```

### `has_commits`

```python
async def has_commits(root: Path) -> bool
```

### `stage`

```python
async def stage(root: Path, paths: list[str]) -> None
```

### `unstage`

```python
async def unstage(root: Path, paths: list[str]) -> None
```

### `discard`

```python
async def discard(root: Path, change: Change) -> None
```

Throw away a file's changes in the working tree; an untracked file is deleted.

### `commit`

```python
async def commit(root: Path, message: str, amend: bool = False, on_line: Callable[[str], None] | None = None) -> Result
```

`git commit` with `message` (its hooks run: their output goes to `on_line`).

### `last_message`

```python
async def last_message(root: Path) -> str
```

### `switch`

```python
async def switch(root: Path, branch: Branch) -> None
```

Make `branch` the current one; a remote one gets its local branch, tracking it.

### `create_branch`

```python
async def create_branch(root: Path, name: str, start: str = '', switch_to: bool = True) -> None
```

### `delete_branch`

```python
async def delete_branch(root: Path, name: str, force: bool = False) -> None
```

### `valid_branch_name`

```python
def valid_branch_name(name: str) -> bool
```

git's rules for a branch name (`git check-ref-format --branch`), without running git.

### `fetch`

```python
async def fetch(root: Path, on_line=None, on_progress=None) -> Result
```

### `pull`

```python
async def pull(root: Path, on_line=None, on_progress=None) -> Result
```

### `push`

```python
async def push(root: Path, status: Status, on_line=None, on_progress=None) -> Result
```

`git push`; a branch with no upstream yet goes to the first remote and tracks it.

### `merging`

```python
async def merging(root: Path) -> bool
```

A merge stopped halfway (its conflicts to solve, then a commit).

### `merge_message`

```python
async def merge_message(root: Path) -> str
```

The message git prepared for the merge's commit (its comment lines left out).

### `merge`

```python
async def merge(root: Path, branch: str, on_line=None) -> Result
```

`git merge` of `branch` into the current one: a conflict leaves it halfway (exit 1).

### `abort_merge`

```python
async def abort_merge(root: Path) -> None
```

### `conflict_kinds`

```python
def conflict_kinds(text: str) -> list[str]
```

A file in conflict: git's markers (`meta`), our side (`mod`), theirs (`add`).

### class `Stash`

```python
class Stash
Stash(ref: str, time: int, message: str)
```

Stash(ref: 'str', time: 'int', message: 'str')


### `parse_stashes`

```python
def parse_stashes(text: str) -> list[Stash]
```

### `stashes`

```python
async def stashes(root: Path) -> list[Stash]
```

### `stash`

```python
async def stash(root: Path, message: str = '') -> None
```

Put the changes aside (the untracked files too) and leave the last commit's files.

### `unstash`

```python
async def unstash(root: Path, ref: str, keep: bool = False) -> None
```

Bring a stash's changes back; without `keep` the stash goes (`pop`).

### `drop_stash`

```python
async def drop_stash(root: Path, ref: str) -> None
```
