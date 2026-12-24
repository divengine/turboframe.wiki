# `turboframe.web`

Source: [turboframe/web/__init__.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/web/__init__.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

The same application in a web browser: `app --web [HOST:PORT] [--res COLSxROWS|auto]`, or to several people with accounts: `app --web-config FILE` (the hosted mode, docs/multiuser-web.md).

An application calls `launch()` first thing in its `main`:

```python
def main() -> None:
    if web.launch():  # --web given: the browser runs the app until the server stops
        return
    MyApp().run()
```

Without `--web` nothing changes: `launch()` returns False and the application runs in its terminal. With it, `launch()` serves the application to a browser and returns True when the server stops. Each browser tab is a session of its own: the application started again, as a child process, with the same arguments less the web ones, speaking Textual's web protocol (`textual.drivers.web_driver`). Nothing of the application changes: it is the same TUI, drawn by a terminal in the page.

- `--web` alone serves on `127.0.0.1:8000`; `--web 127.0.0.1:9090`, `--web :9090`, `--web localhost`
  and `--web [::1]:9090` (IPv6 in brackets) choose the address. `--web=ADDRESS` is never ambiguous; after a
  bare `--web` the next argument is taken as the address only when it looks like one.
- `--res 120x60` fixes the terminal at 120 columns by 60 rows of cells, whatever the browser's size (the page
  scales it); `--res auto` (the default) follows the browser window.
- Only loopback addresses are served (127.0.0.0/8, ::1, `localhost`). The page is opened with a URL that holds
  a secret token, printed once on the terminal; see `turboframe.web.server` for what protects the server.

The hosted mode: `app --web-config FILE [--web ADDRESS] [--res SIZE]` serves the application to the accounts of the configuration (`turboframe web configure` writes it), each signing in from TurboFrame's login desktop. Only an application that declares it supports the mode serves it: `launch(hosted=True)` says that it starts programs only through TurboFrame (or checks `turboframe.hosting.current().programs_allowed` first). `--web` and `--res` then replace the file's `server.listen` and `server.res`, under the file's rules (a network address needs TLS; behind a proxy, loopback only).

The server needs the `web` extra (aiohttp), the hosted mode the `hosted` extra too; this module needs neither, so an application can import it always.

## Contents

[`DEFAULT_HOST`](#default_host), [`DEFAULT_PORT`](#default_port), [`MAX_COLS`](#max_cols), [`MAX_ROWS`](#max_rows), [`MIN_COLS`](#min_cols), [`MIN_ROWS`](#min_rows), [`WEB_CHILD_ENV`](#web_child_env), [`WebOptions`](#class-weboptions), [`WebUsageError`](#class-webusageerror), [`child_argv`](#child_argv), [`is_loopback`](#is_loopback), [`launch`](#launch), [`parse_address`](#parse_address), [`parse_res`](#parse_res), [`split_web_args`](#split_web_args)

### `DEFAULT_HOST`

`'127.0.0.1'`

### `DEFAULT_PORT`

`8000`

### `MAX_COLS`

`500`

### `MAX_ROWS`

`300`

### `MIN_COLS`

`20`

### `MIN_ROWS`

`10`

### `WEB_CHILD_ENV`

`'TURBOFRAME_WEB_CHILD'`

### class `WebOptions`

```python
class WebOptions
WebOptions(host: str = '127.0.0.1', port: int = 8000, res: tuple[int, int] | None = None, config: str | None = None, listen: str | None = None, res_given: bool = False)
```

Where to serve and the terminal's size: `res` (columns, rows) fixed, or None to follow the browser.

- **`url_host`** (property): The host as a URL writes it (an IPv6 address in brackets).

### class `WebUsageError`

```python
class WebUsageError(ValueError)
```

A `--web` or `--res` the launcher cannot use; the message says why, for the user.


### `child_argv`

```python
def child_argv(rest: list[str]) -> list[str]
```

The command that starts the application again with `rest` as its arguments: the same interpreter and script (or `-m` module) as now, or the frozen executable itself. Never a shell.

### `is_loopback`

```python
def is_loopback(host: str) -> bool
```

`host` is this machine only: `localhost` or a loopback address (127.0.0.0/8, ::1).

### `launch`

```python
def launch(argv: list[str] | None = None, *, title: str | None = None, max_sessions: int = 4, open_browser: bool = False, hosted: bool = False, hosted_env: tuple[str, ...] = ()) -> bool
```

Serve the application to a browser when `argv` (by default `sys.argv`) has `--web` (or, with `hosted`, `--web-config`); True once the server stopped (Ctrl+C), False without them: the application then runs in its terminal as always.

`hosted=True` declares that the application supports the hosted mode (docs/multiuser-web.md, 9): it starts programs only through TurboFrame, or checks `turboframe.hosting.current().programs_allowed` first. `hosted_env` names environment variables of the server its sessions get (8.3); nothing else of the server's environment reaches them.

A usage error, a missing extra, an invalid configuration or a port in use ends the program with a message and exit status 2. In a session's own process (`WEB_CHILD_ENV`) it returns False: the web arguments were removed, and a nested `--web` is refused rather than served again.

### `parse_address`

```python
def parse_address(text: str | None, *, loopback_only: bool = True) -> tuple[str, int]
```

`HOST:PORT`, `HOST`, `:PORT` or `[IPV6]:PORT` as `(host, port)`; empty or None is the default. Only loopback hosts are accepted (`WebUsageError` says why another one is not), unless `loopback_only` is False: the hosted mode's configuration, which requires TLS for the others (`turboframe.web.config`).

### `parse_res`

```python
def parse_res(text: str | None) -> tuple[int, int] | None
```

`COLSxROWS` (cells, not pixels) as `(cols, rows)`; `auto`, empty or None is None (follow the browser). The size must be from `MIN_COLS`x`MIN_ROWS` to `MAX_COLS`x`MAX_ROWS`.

### `split_web_args`

```python
def split_web_args(args: list[str]) -> tuple[WebOptions | None, list[str]]
```

`args` (without the program) as `(options, the rest)`: `options` is None without `--web` or `--web-config`. `--res` without either is a `WebUsageError`, as is a value given twice. The rest keeps its order. With `--web-config` the address may be any (the configuration's rules apply to it).
