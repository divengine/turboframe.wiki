# `turboframe.vfs`

Source: [turboframe/vfs.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/vfs.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

A workspace's files under one root, named by virtual paths: `/` is the root and nothing outside it can be named (docs/multiuser-web.md, 10).

`RootedFS(root)` lists, reads, writes, makes, moves and deletes inside `root`. A path is always `/`-separated and absolute from the root (`/notes/plan.md`); `..` never climbs above `/`. The rules, against a tree that may change while an operation runs:

- Refused names: control characters, `\`, `:` (drives, Windows' alternate streams), a UNC or device prefix,
  Windows' device names (`CON`, `NUL`, `COM1`... with or without an extension, everywhere, for portability),
  a name ending in a dot or a space, a name over 255 bytes, a path over 4096.
- Symbolic links, junctions and other reparse points are never followed, inside the root or not: listed as
  `link` and refused on use (deleting one removes the link only). FIFOs, sockets and devices are `other`.
- A regular file with more than one hard link is refused by default (`hard_links="refuse"`): its other name may
  be outside the root. Saves replace the file (a new one renamed over the name), so they never write through a
  hard link.
- Crossing into another file system below the root is refused by default (`cross_mounts="refuse"`).
- POSIX: every operation walks from a descriptor of the root, one component at a time, with `O_NOFOLLOW`; no
  path string is resolved by the kernel past a held descriptor, so a link swapped in after a check is not
  followed. Windows: each folder of the path is opened without following reparse points and held, without
  delete sharing, for the operation, so it cannot be renamed or replaced meanwhile; files are opened the same way
  and checked on their handle.

Errors are `VfsError` (an `OSError`) and name the virtual path only, never the real root.

## Contents

[`Entry`](#class-entry), [`MAX_NAME`](#max_name), [`MAX_PATH`](#max_path), [`RootedFS`](#class-rootedfs), [`VfsChanged`](#class-vfschanged), [`VfsError`](#class-vfserror), [`normalize`](#normalize)

### class `Entry`

```python
class Entry
Entry(name: str, path: str, kind: str, size: int, mtime_ns: int, links: int = 1)
```

One name in a folder: `kind` is `file`, `folder`, `link` or `other` (a FIFO, a socket, a device).


### `MAX_NAME`

`255`

### `MAX_PATH`

`4096`

### class `RootedFS`

```python
class RootedFS
RootedFS(root: str | os.PathLike, *, hard_links: str = 'refuse', cross_mounts: str = 'refuse')
```

The workspace whose root is `root`; `close()` (or `with`) releases what it holds.

- **`close() -> None`**
- **`resolve(path: str) -> Path`**: The real path of `path`, after checking that no part of it is a link. For a component that needs a real path (a program's argument); it is a snapshot: use the methods here to read and write.
- **`virtual(real: str | os.PathLike) -> str`**: The virtual path of `real`, a path under the root (compared as written, links not resolved).
- **`stat(path: str) -> Entry`**
- **`list(path: str = '/') -> list[Entry]`**: The folder's entries, sorted by name; links and others included, so that the user sees them.
- **`read_bytes(path: str, *, limit: int | None = None) -> bytes`**: The file's bytes; `VfsError` (EFBIG) when it is larger than `limit`.
- **`write_bytes(path: str, data: bytes, *, expected: Stamp | None = None, overwrite: bool = False) -> Stamp`**: Save `data` to `path`, atomically: a new file in the same folder, renamed over the name. `expected` is what the file was when read (None for a new one); a file that changed since raises `VfsChanged` unless `overwrite`. Returns the new stamp.
- **`mkdir(path: str) -> None`**
- **`move(source: str, target: str) -> None`**: Rename `source` to `target`; an existing `target` is not replaced.
- **`delete(path: str) -> None`**: Delete a file, a link (not what it points to) or an empty folder.
- **`walk(path: str = '/', *, limit: int = 20000) -> Iterator[str]`**: The virtual paths of the regular files below `path`, at most `limit`; links and other file systems (unless allowed) are not entered.

### class `VfsChanged`

```python
class VfsChanged(VfsError)
```

The file changed on disk since it was read or last saved.


### class `VfsError`

```python
class VfsError(OSError)
VfsError(code: int, message: str, path: str = '')
```

An operation the workspace refuses or cannot do; the message names the virtual path only.


### `normalize`

```python
def normalize(path: str) -> tuple[str, ...]
```

`path`'s names from the root: `/a/./b/../c` is `("a", "c")`; `/` is `()`. `..` above `/` stays at `/`. `VfsError` for a path that is not absolute, a UNC or device prefix, or a refused name.
