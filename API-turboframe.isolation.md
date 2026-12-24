# `turboframe.isolation`

Source: [turboframe/isolation.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/isolation.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

Operating system isolation for a hosted session: one interface, a backend per platform (docs/multiuser-web.md, 11).

A `Sandbox` says what a session may reach (its workspace, its home, the installation, extra paths, the network, limits, its environment). `backend(name)` gives the backend for this platform (`"auto"`) or one by name; `check()` runs its trial once and says whether it is available and what it guarantees; `start()` runs a program inside, as an `asyncio.subprocess.Process` (on Windows an object with the same interface: `turboframe.appcontainer.SandboxedProcess`).

The rule that matters: **no backend ever starts a process unconfined.** A backend that is missing, fails its trial, or does not exist on this platform raises `IsolationUnavailable` with the reason; the caller disables what needs isolation and shows that reason. The backends are a fixed table (`BACKENDS`), not plugins.

## Contents

[`GUARANTEES`](#guarantees), [`BACKENDS`](#backends), [`Availability`](#class-availability), [`Backend`](#class-backend), [`Bubblewrap`](#class-bubblewrap), [`IsolationUnavailable`](#class-isolationunavailable), [`Limits`](#class-limits), [`Sandbox`](#class-sandbox), [`Unsupported`](#class-unsupported), [`backend`](#backend), [`default_install`](#default_install), [`disabled_message`](#disabled_message), [`parse_size`](#parse_size)

### `GUARANTEES`

`('files', 'processes', 'identity', 'network', 'environment', 'limits', 'accounts')`

### `BACKENDS`

`dict (2 entries)`

### class `Availability`

```python
class Availability
Availability(available: bool, reason: str = '', guarantees: frozenset[str] = frozenset())
```

Whether a backend can be used here; `reason` says why not (for the user), `guarantees` what it enforces (a subset of `GUARANTEES`).


### class `Backend`

```python
class Backend
```

One platform's isolation. `check()` runs the trial once; `start()` runs `argv` in a `Sandbox`.

- **`check(*, again: bool = False) -> Availability`**
- **`require() -> None`**: Raise `IsolationUnavailable` unless the trial passed.
- **`async start(argv: Sequence[str], sandbox: Sandbox, **kwargs: Any) -> asyncio.subprocess.Process`**
- **`inside(sandbox: Sandbox) -> tuple[Path, Path]`**: The workspace and the home as the program inside sees them: the host's paths, unless the backend mounts them elsewhere (bubblewrap: `/workspace` and `/home/ACCOUNT`).

### class `Bubblewrap`

```python
class Bubblewrap(Backend)
Bubblewrap(program: str | None = None, root: Path = PosixPath('/'))
```

Linux: the session in a bubblewrap sandbox (docs/multiuser-web.md, 11.4).

- **`executable() -> str | None`**
- **`home_inside(sandbox: Sandbox) -> str`**
- **`inside(sandbox: Sandbox) -> tuple[Path, Path]`**
- **`command(argv: Sequence[str], sandbox: Sandbox) -> list[str]`**: The `bwrap` command that runs `argv` in `sandbox` (no check of the sandbox: see `start`).
- **`async start(argv: Sequence[str], sandbox: Sandbox, **kwargs: Any) -> asyncio.subprocess.Process`**: Run `argv` in `sandbox`; `kwargs` go to `asyncio.create_subprocess_exec` (pipes). Raises `IsolationUnavailable` if the trial failed and `ValueError` if the sandbox is wrong.

### class `IsolationUnavailable`

```python
class IsolationUnavailable(OSError)
```

The sandbox cannot be used here; `str()` says why, for the user.


### class `Limits`

```python
class Limits
Limits(memory: int | None = None, open_files: int | None = None, file_size: int | None = None)
```

Per session: address space (memory), open files and the largest file written, in bytes and counts.


### class `Sandbox`

```python
class Sandbox
Sandbox(account: str, workspace: Path, home: Path, install: tuple[Path, ...] = (), ro_paths: tuple[Path, ...] = (), rw_paths: tuple[Path, ...] = (), network: str = 'none', limits: Limits = Limits(memory=None, open_files=None, file_size=None), env: Mapping[str, str] = <factory>)
```

What a session may reach. Paths are the host's; inside, the workspace is the current folder and `HOME` is the account's home. `install` is read-only (the interpreter and the application), `ro_paths` and `rw_paths` are the administrator's extra paths, `env` the environment's allow-list (8.3).

- **`problems() -> list[str]`**: What is wrong with it, as messages: an empty list when a backend may use it.

### class `Unsupported`

```python
class Unsupported(Backend)
Unsupported(name: str, reason: str)
```

A platform, or a backend, with no adequate isolation: never starts anything.

- **`async start(argv: Sequence[str], sandbox: Sandbox, **kwargs: Any) -> asyncio.subprocess.Process`**

### `backend`

```python
def backend(name: str = 'auto', *, platform: str | None = None) -> Backend
```

The backend called `name`, or this platform's for `"auto"`: always a `Backend`, whose `check()` says why when it cannot be used (it never falls back to running unconfined).

### `default_install`

```python
def default_install() -> tuple[Path, ...]
```

The application's installation, read-only in the sandbox: the frozen executable's folder, or the interpreter's prefixes (a virtual environment and the Python it was made from). An editable install's sources are not included: give them as `ro_paths`.

### `disabled_message`

```python
def disabled_message(reason: str) -> str
```

What a user is told where programs and consoles are disabled for lack of isolation.

### `parse_size`

```python
def parse_size(text: str | int) -> int
```

`"2g"`, `"512m"`, `"64k"` or a number of bytes, as bytes.
