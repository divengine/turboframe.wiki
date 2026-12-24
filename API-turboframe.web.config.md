# `turboframe.web.config`

Source: [turboframe/web/config.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/web/config.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

The hosted web mode's configuration: one YAML file, read and checked whole (the `hosted` extra: ruamel.yaml).

`load(path)` reads the file the administrator wrote (docs/multiuser-web.md, 4) and returns a `HostedConfig`, or raises `ConfigError` with every problem found, each naming its key (`accounts[2].workspaces`) and never a password hash. Nothing is started, bound or created: the server and `turboframe web config check` call it first and stop on an error.

- The parser is ruamel.yaml in safe mode (no tags, no Python objects); a key given twice is an error, and so is a
  key this version does not know, so a misspelt option is not ignored.
- Accounts are in the file (`accounts:`) or in a second file it names (`accounts_file:`), not both. The file
  that holds the hashes must not be writable by anyone but its owner nor readable by others, and must belong to
  the user reading it or to root (POSIX); on Windows its access list is the tool's to set.
- An account that cannot sign in (disabled, or without a workspace) is a warning, not an error.

## Contents

[`Account`](#class-account), [`ConfigError`](#class-configerror), [`ExecutionPolicy`](#class-executionpolicy), [`HostedConfig`](#class-hostedconfig), [`LoginPolicy`](#class-loginpolicy), [`Problem`](#class-problem), [`ServerConfig`](#class-serverconfig), [`SessionPolicy`](#class-sessionpolicy), [`Workspace`](#class-workspace), [`cookie_name`](#cookie_name), [`file_problems`](#file_problems), [`load`](#load), [`parse_duration`](#parse_duration)

### class `Account`

```python
class Account
Account(id: str, name: str, password: str, enabled: bool = True, workspaces: tuple[str, ...] = ())
```

Account(id: 'str', name: 'str', password: 'str', enabled: 'bool' = True, workspaces: 'tuple[str, ...]' = ())


### class `ConfigError`

```python
class ConfigError(ValueError)
ConfigError(path: Path, problems: list[Problem])
```

The configuration cannot be used; `problems` says every reason found, each with its key.


### class `ExecutionPolicy`

```python
class ExecutionPolicy
ExecutionPolicy(isolation: str = 'none', programs: str = 'deny', network: str = 'none', limits: Limits = Limits(memory=None, open_files=None, file_size=None), ro_paths: tuple[Path, ...] = (), rw_paths: tuple[Path, ...] = ())
```

docs/multiuser-web.md, 9 and 11.8: the isolation backend (none, auto, bubblewrap, appcontainer), whether sessions may run programs, their network, limits and the administrator's extra paths.


### class `HostedConfig`

```python
class HostedConfig
HostedConfig(path: Path, server: ServerConfig, sessions: SessionPolicy, login: LoginPolicy, execution: ExecutionPolicy, workspaces: dict[str, Workspace], accounts: dict[str, Account], accounts_path: Path, warnings: tuple[Problem, ...] = ())
```

HostedConfig(path: 'Path', server: 'ServerConfig', sessions: 'SessionPolicy', login: 'LoginPolicy', execution: 'ExecutionPolicy', workspaces: 'dict[str, Workspace]', accounts: 'dict[str, Account]', accounts_path: 'Path', warnings: 'tuple[Problem, ...]' = ())


### class `LoginPolicy`

```python
class LoginPolicy
LoginPolicy(attempts: int = 5, window: float = 900.0, lockout: float = 900.0, min_password: int = 8)
```

LoginPolicy(attempts: 'int' = 5, window: 'float' = 900.0, lockout: 'float' = 900.0, min_password: 'int' = 8)


### class `Problem`

```python
class Problem
Problem(key: str, message: str)
```

One thing wrong (or, as a warning, worth knowing) in the configuration: where, and what.


### class `ServerConfig`

```python
class ServerConfig
ServerConfig(host: str, port: int, public_url: str, certificate: Path | None = None, key: Path | None = None, behind_proxy: bool = False, res: tuple[int, int] | None = None, state: Path = PosixPath('.'), title: str | None = None, theme: str | None = None)
```

ServerConfig(host: 'str', port: 'int', public_url: 'str', certificate: 'Path | None' = None, key: 'Path | None' = None, behind_proxy: 'bool' = False, res: 'tuple[int, int] | None' = None, state: 'Path' = PosixPath('.'), title: 'str | None' = None, theme: 'str | None' = None)

- **`secure`** (property): Browsers reach it over HTTPS (its own TLS, or a proxy's).

### class `SessionPolicy`

```python
class SessionPolicy
SessionPolicy(max_total: int = 16, max_per_user: int = 3, max_login: int = 8, idle: float = 1800.0, lifetime: float = 43200.0, reconnect_grace: float = 120.0, on_logout: str = 'end')
```

SessionPolicy(max_total: 'int' = 16, max_per_user: 'int' = 3, max_login: 'int' = 8, idle: 'float' = 1800.0, lifetime: 'float' = 43200.0, reconnect_grace: 'float' = 120.0, on_logout: 'str' = 'end')


### class `Workspace`

```python
class Workspace
Workspace(id: str, root: Path, title: str = '', hard_links: str = 'refuse', cross_mounts: str = 'refuse')
```

Workspace(id: 'str', root: 'Path', title: 'str' = '', hard_links: 'str' = 'refuse', cross_mounts: 'str' = 'refuse')


### `cookie_name`

```python
def cookie_name(public_url: str) -> str
```

The authentication cookie's name for an application served at `public_url` (docs/multiuser-web.md, 6.5): `__Host-` (host only, Secure, Path=/) over HTTPS, and 12 hex digits of the URL's SHA-256, so two applications on one host name but two ports do not overwrite each other's cookie.

### `file_problems`

```python
def file_problems(path: Path) -> list[Problem]
```

Why `path` (a file holding password hashes) is not protected enough: on POSIX, writable by group or others, readable by others, or owned by another user than the one reading it (root excepted). Empty when it is fine, and on Windows, where access lists are the tool's to set.

### `load`

```python
def load(path: str | os.PathLike, *, pending: Mapping[Path, str] | None = None) -> HostedConfig
```

The configuration in `path`, checked whole; `ConfigError` with every problem otherwise.

`pending` maps absolute paths to texts not written yet, read instead of those files: `turboframe web` checks a change this way before writing it. Their permissions are not checked (the tool writes them 0600).

### `parse_duration`

```python
def parse_duration(value: Any) -> float
```

`90s`, `30m`, `12h`, `7d`, or a number of seconds, as seconds (above zero); `ValueError` otherwise.
