# `turboframe.hosting`

Source: [turboframe/hosting.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/hosting.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

The hosted session's context and its execution policy (docs/multiuser-web.md, 8.1, 8.3 and 9).

In the hosted web mode the server starts one process per session, inside the isolation backend's sandbox when there is one (11.2: the session is sandboxed, not each program), and gives it its context in the environment (`TURBOFRAME_HOSTED`, JSON): who signed in, the workspace, whether programs may run. Never a secret.

```python
from turboframe import hosting
```

```python
ctx = hosting.current()        # None natively and in the local web mode
ctx.user                       # Identity: id, name, workspaces
ctx.workspace                  # HostedWorkspace: id, title, root (as the session sees it); .fs() its VFS
ctx.programs_allowed           # only with programs: allow and an isolation backend
```

- `check_programs()` raises `ProgramsNotAllowed` (an `OSError`) in a hosted session that may not run
  programs: `turboframe.process`, the console and the language servers call it before they start anything.
  `programs_allowed()` is the same question without raising (True natively), for the components that hide
  their commands instead.
- A context that is present but cannot be read is an error, and programs are refused: a broken context never
  turns a hosted session into a native one.
- `Folders`: the account's own folders (home, config, data, cache, temp), all inside its home, so a sandbox
  that mounts the home carries them; `create()` makes them private (0700 on POSIX).
- `session_env()`: the session's environment, an allow-list (8.3): nothing else of the server's.

## Contents

[`ENV`](#env), [`Folders`](#class-folders), [`HostedWorkspace`](#class-hostedworkspace), [`HostingContext`](#class-hostingcontext), [`HostingError`](#class-hostingerror), [`Identity`](#class-identity), [`ProgramsNotAllowed`](#class-programsnotallowed), [`check_programs`](#check_programs), [`current`](#current), [`current_or_refused`](#current_or_refused), [`programs_allowed`](#programs_allowed), [`session_env`](#session_env), [`use`](#use)

### `ENV`

`'TURBOFRAME_HOSTED'`

### class `Folders`

```python
class Folders
Folders(home: Path)
```

An account's folders. Everything is inside `home`, the one folder a sandbox mounts for the account: `.config`, `.local/share`, `.cache` and `.tmp` (the XDG places; on Windows `APPDATA` and `LOCALAPPDATA` point at the first two).

- **`of(cls, state: Path, account: str) -> Folders`**: The folders of `account` below the server's `state` folder: `STATE/ACCOUNT/home`.
- **`create() -> None`**: Make them, private: 0700 on POSIX, the account folder above `home` too. On Windows they inherit the state folder's access list (the AppContainer backend grants the account's container its home).

### class `HostedWorkspace`

```python
class HostedWorkspace
HostedWorkspace(id: str, title: str, root: Path, hard_links: str = 'refuse', cross_mounts: str = 'refuse')
```

The session's workspace. `root` is the folder as the session's process sees it (inside a sandbox, the sandbox's mount point): for opening files through `fs()`, never to show (the user sees virtual paths).

- **`fs()`**: A `turboframe.vfs.RootedFS` over the workspace.

### class `HostingContext`

```python
class HostingContext
HostingContext(user: Identity, workspace: HostedWorkspace, home: Path, programs: str = 'deny', isolation: str = 'none', guarantees: tuple[str, ...] = (), refusal: str = '', started: float | None = None, ends: float | None = None, extra: Mapping[str, str] = <factory>)
```

What a hosted session knows of itself (8.1). `isolation` names the backend the server ran it in (`none` without one); `refusal` is the reason shown when programs are refused, if the server has a more precise one (a platform without isolation).

- **`programs_allowed`** (property): Programs, consoles and the components that start them: only with `programs: allow` and a backend.
- **`reason() -> str`**: Why programs are refused, for the user: "Programs and consoles are disabled on this server: ...".
- **`to_json() -> str`**
- **`environ() -> dict[str, str]`**: The variable the server puts in the session's environment.
- **`from_json(cls, text: str) -> HostingContext`**: The context in `text`; `HostingError` for anything unexpected (a key missing, a wrong type).

### class `HostingError`

```python
class HostingError(ValueError)
```

The context in the environment is there but cannot be read.


### class `Identity`

```python
class Identity
Identity(id: str, name: str, workspaces: tuple[str, ...])
```

Who signed in: never the password or its hash.


### class `ProgramsNotAllowed`

```python
class ProgramsNotAllowed(OSError)
```

This hosted session may not run programs; `str()` says why, for the user. An `OSError`, so a caller that already shows a message for a program not found shows this one.


### `check_programs`

```python
def check_programs() -> None
```

Raise `ProgramsNotAllowed` with the reason in a hosted session that may not run programs.

### `current`

```python
def current() -> HostingContext | None
```

This process's context: None natively and in the local web mode. Read from the environment once. `HostingError` when the variable is there but cannot be read (and stays so: it is not read again).

### `current_or_refused`

```python
def current_or_refused() -> HostingContext | bool | None
```

`current()`, or True when the context cannot be read: anything but None means a hosted session.

### `programs_allowed`

```python
def programs_allowed() -> bool
```

True natively and in the local web mode; in a hosted session, its policy. False if the context cannot be read (refused, never allowed by mistake).

### `session_env`

```python
def session_env(folders: Folders, *, base: Mapping[str, str] | None = None, names: Iterable[str] = (), platform: str | None = None) -> dict[str, str]
```

The environment of a session whose folders are `folders` (as the session sees them): from `base` (`os.environ`) only the allowed names (8.3), `LC_*`, TurboFrame's and Textual's variables, and the `names` the application asks for; then the account's home, configuration, data, cache and temporary folders. The context itself is added by the server (`HostingContext.environ()`).

### `use`

```python
def use(context: HostingContext | None | object = <object object>) -> None
```

Set this process's context (tests; a server that runs a session in its own process), or, without an argument, forget it so that `current()` reads the environment again.
