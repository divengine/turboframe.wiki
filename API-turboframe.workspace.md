# `turboframe.workspace`

Source: [turboframe/workspace.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/workspace.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

The files TurboFrame's components show: the computer's natively, the workspace's in a hosted session (docs/multiuser-web.md, 10, "Use").

`path(text)` is what a component makes a path with. Natively and in the local web mode it is `pathlib.Path` and nothing changes. In a hosted session it is a `WorkspacePath`: a virtual path (`/notes/plan.md`, `/` the workspace's root) whose operations go through the session's `turboframe.vfs.RootedFS`. So the file dialog, the explorer, find in files, the recent files and the editors open and save inside the workspace, and show virtual paths; the real root never appears.

A `WorkspacePath` refuses to be a path of the computer: `os.fspath` (and so `open`, `os.*`, `shutil`) raises `TypeError`. A component that forgot to go through this module fails, instead of reaching a real path that happens to share the virtual path's name.

`start()` is where components begin (the current folder natively, `/` hosted); `real(p)` gives a program the real path of a workspace path (a snapshot, after the VFS's checks).

## Contents

[`WorkspacePath`](#class-workspacepath), [`copy`](#copy), [`count`](#count), [`hosted`](#hosted), [`normal`](#normal), [`path`](#path), [`real`](#real), [`rmtree`](#rmtree), [`shown`](#shown), [`start`](#start), [`typed`](#typed), [`use`](#use), [`vfs`](#vfs), [`walk`](#walk)

### class `WorkspacePath`

```python
class WorkspacePath(PurePosixPath)
```

A path in the hosted workspace; `/` is its root. Pure operations (`name`, `parent`, `/`, `relative_to`...) are `PurePosixPath`'s; the others go through the VFS.

- **`resolve(strict: bool = False) -> WorkspacePath`**
- **`absolute() -> WorkspacePath`**
- **`expanduser() -> WorkspacePath`**
- **`cwd(cls) -> WorkspacePath`**
- **`entry()`**: The VFS's `Entry` (`OSError` when it is not there or refused).
- **`stat(*, follow_symlinks: bool = True) -> SimpleNamespace`**: What `os.stat` gives that components read: mode (the kind only), size, times, link count.
- **`lstat() -> SimpleNamespace`**
- **`exists(*, follow_symlinks: bool = True) -> bool`**
- **`is_dir(*, follow_symlinks: bool = True) -> bool`**
- **`is_file(*, follow_symlinks: bool = True) -> bool`**
- **`is_symlink() -> bool`**
- **`samefile(other: Any) -> bool`**
- **`iterdir() -> Iterator[WorkspacePath]`**
- **`read_bytes(limit: int | None = None) -> bytes`**
- **`read_text(encoding: str | None = 'utf-8', errors: str | None = 'strict') -> str`**
- **`write_bytes(data: bytes) -> int`**
- **`write_text(data: str, encoding: str | None = 'utf-8', errors: str | None = 'strict', newline: str | None = None) -> int`**
- **`touch(exist_ok: bool = True) -> None`**
- **`mkdir(mode: int = 511, parents: bool = False, exist_ok: bool = False) -> None`**
- **`rename(target: Any) -> WorkspacePath`**
- **`replace(target: Any) -> WorkspacePath`**
- **`unlink(missing_ok: bool = False) -> None`**
- **`rmdir() -> None`**
- **`open(*args, **kwargs)`**

### `copy`

```python
def copy(source: Path | WorkspacePath, target: Path | WorkspacePath) -> None
```

Copy a file or a folder (natively links are copied as links; in a workspace they are left out).

### `count`

```python
def count(folder: Path | WorkspacePath) -> int
```

How many files and folders `folder` holds, at any depth.

### `hosted`

```python
def hosted() -> bool
```

Components work on a hosted workspace (an unreadable context counts as hosted: refused, never the disk).

### `normal`

```python
def normal(value: Path | WorkspacePath) -> Path | WorkspacePath
```

`..` and `.` resolved by the names (links followed where they exist, natively).

### `path`

```python
def path(value: Any = '.') -> Path | WorkspacePath
```

A component's path: `Path(value)` natively; hosted, the virtual path (a relative one is from `/`).

### `real`

```python
def real(value: Any) -> Path
```

The real path of a component's path, for a program's argument: itself natively; hosted, the VFS's `resolve` (after it checked that no part is a link). A snapshot: read and write through the paths here.

### `rmtree`

```python
def rmtree(folder: Path | WorkspacePath) -> None
```

Delete a folder and what it holds (links themselves, never what they point to).

### `shown`

```python
def shown(value: Any) -> str
```

How a path is shown: virtual in a hosted session, `~` for the home folder natively.

### `start`

```python
def start() -> Path | WorkspacePath
```

Where components begin: the current folder natively, the workspace's root hosted.

### `typed`

```python
def typed(text: str, base: Path | WorkspacePath) -> Path | WorkspacePath
```

A path the user typed, relative to `base` unless absolute (`~` natively is the home folder).

### `use`

```python
def use(fs: Any = None) -> None
```

Forget the cached workspace (tests, a new context); with `fs`, use it.

### `vfs`

```python
def vfs()
```

The hosted session's `RootedFS`, or None natively. `OSError` when the context cannot be read.

### `walk`

```python
def walk(root: Path | WorkspacePath, *, everything: bool = False) -> Iterator[tuple[Path | WorkspacePath, list[str], list[str]]]
```

`os.walk` for both kinds: (folder, folder names, file names), top down; the caller may prune the folder names. A `WorkspacePath` is walked through the VFS: links are never entered, and they (and FIFOs, sockets, devices) are among the file names only with `everything` (natively `os.walk` lists them).
