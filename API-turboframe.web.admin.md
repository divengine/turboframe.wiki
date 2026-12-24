# `turboframe.web.admin`

Source: [turboframe/web/admin.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/web/admin.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

`turboframe web`: the administrator's tool for the hosted mode's file (docs/multiuser-web.md, 3 and 4.3-4.4).

```python
turboframe web configure [FILE]              guided creation or change of the file
turboframe web config check [FILE]           validates as the server would; exit status 0, 1 or 2
turboframe web user add ID [--name NAME] [--workspace WS]...
turboframe web user passwd|disable|enable ID
turboframe web user workspaces ID WS...
turboframe web user list
turboframe web workspace add ID ROOT [--title TITLE]
turboframe web workspace remove ID
```

`FILE` (or `--config FILE` before the command) defaults to `$TURBOFRAME_WEB_CONFIG`, then to `./turboframe-web.yaml`. Also `python -m turboframe.web.admin` (without the word `web`).

- Passwords are asked twice through `getpass`; a terminal that cannot hide them stops the tool. Only their
  Argon2id hashes are written, and no hash is ever printed.
- Every change is checked as the server would check the file (`config.load` with the new texts) before it is
  written; a change that would leave the file invalid is not written.
- Files are written atomically (a temporary file in the same folder, synced, then `os.replace`) and private:
  0600 on POSIX; on Windows an access list for the current user, Administrators and SYSTEM only.
- ruamel.yaml's round trip keeps the keys the tool does not touch, their order and their comments.

Needs the `hosted` extra (ruamel.yaml, argon2-cffi).

## Contents

[`DEFAULT_FILE`](#default_file), [`ENV`](#env), [`Admin`](#class-admin), [`Stop`](#class-stop), [`Terminal`](#class-terminal), [`config_path`](#config_path), [`main`](#main), [`run`](#run), [`write_private`](#write_private)

### `DEFAULT_FILE`

`'turboframe-web.yaml'`

### `ENV`

`'TURBOFRAME_WEB_CONFIG'`

### class `Admin`

```python
class Admin
Admin(path: Path, terminal: Terminal | None = None, *, hasher: Callable[[], PasswordHasher] = <function hasher>)
```

The commands, over the file at `path` (and the accounts file it names, if any).

- **`check() -> int`**: `config check`: the file as the server reads it, plus what only a check reports (old hashes, the isolation backend's trial). 0 when it can be served, 1 otherwise.
- **`user_add(ident: str, name: str | None, workspaces: Sequence[str]) -> None`**
- **`user_passwd(ident: str) -> None`**
- **`user_enable(ident: str, enabled: bool) -> None`**
- **`user_workspaces(ident: str, workspaces: Sequence[str]) -> None`**
- **`user_list() -> None`**
- **`workspace_add(ident: str, root: str, title: str | None) -> None`**
- **`workspace_remove(ident: str) -> None`**
- **`configure() -> None`**: Guided: the address, TLS or a proxy, the public URL, the state folder, the limits, and the first workspace and account when there are none; a summary (a difference for a file that exists), then written after a yes.

### class `Stop`

```python
class Stop(Exception)
Stop(message: str, status: int = 1)
```

The tool stops here: `str(self)` is for the administrator, `status` is the exit status.


### class `Terminal`

```python
class Terminal
```

The questions the tool asks and what it says; tests give another one.

- **`say(text: str = '') -> None`**
- **`ask(prompt: str, default: str = '') -> str`**
- **`secret(prompt: str) -> str`**: A password, never echoed: a terminal where `getpass` would show it stops the tool instead.
- **`yes(prompt: str) -> bool`**

### `config_path`

```python
def config_path(given: str | None) -> Path
```

The file to work on: `given`, else `$TURBOFRAME_WEB_CONFIG`, else `./turboframe-web.yaml`.

### `main`

```python
def main(argv: Sequence[str] | None = None) -> int
```

### `run`

```python
def run(argv: Sequence[str] | None = None, *, prog: str = 'turboframe web', terminal: Terminal | None = None, hasher: Callable[[], PasswordHasher] = <function hasher>) -> int
```

The tool's commands; the exit status (0 done, 1 refused or invalid, 2 usage).

### `write_private`

```python
def write_private(path: Path, text: str) -> None
```

Replace `path` with `text` at once: a private temporary file in the same folder (0600 from its creation on POSIX, its access list set before anything is written on Windows), synced, then renamed.
