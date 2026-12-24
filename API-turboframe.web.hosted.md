# `turboframe.web.hosted`

Source: [turboframe/web/hosted.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/web/hosted.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

The hosted web mode's server: accounts, sign-in, sessions per tab (docs/multiuser-web.md, 6, 7.1, 7.3, 8.3).

`HostedServer(argv, config)` serves the application `argv` to the accounts of `config` (`web.config`). The local `--web` mode (`web.server`) does not change.

Routes (6.1):

```python
GET  /                   the page, in login state or application state (by the cookie)
GET  /static/NAME        the page's fixed files
GET  /ws/login           a login context (7.1), within max_login; refused once signed in
POST /auth               {"ticket": T}: a one-use ticket for the authentication cookie
GET  /ws[?session=ID]    the application session: this tab's own taken back, or a new one (6.4)
POST /logout             ends the sign-in and its sessions, clears the cookie
```

- Every request's `Host` must be the public URL's; every WebSocket and `POST` must have its `Origin`. `POST`
  bodies are small JSON. Under HTTPS the cookie is `__Host-` and `Secure`, and `Strict-Transport-Security` is
  sent (without `includeSubDomains`).
- TLS is the server's own (`server.tls`: TLS 1.2 or later) or a proxy's on this machine (`behind_proxy`: the
  client address for the throttle is then `X-Forwarded-For`'s last entry, from loopback only).
- A login context is a process of its own per tab that runs none of the application's code
  (`python -I -m turboframe.ui.login`; a frozen executable runs its login hook instead), in an empty temporary
  folder with the allow-listed environment. It sends `turboframe-login` (user, password, workspace) on its output;
  the server never forwards that type, verifies it (`web.auth.sign_in`: throttle, Argon2id), and answers it
  (`turboframe-login-result`) or gives the page a ticket (`["turboframe-signed-in", T]`) and ends it.
- A session is the application's process, inside the isolation backend's sandbox when there is one (11.2), with
  its account's folders and environment (`hosting.Folders`, `hosting.session_env`) and its context
  (`hosting.HostingContext`). A dropped connection detaches it: it keeps running, its output is dropped, until
  its tab takes it back (`turboframe-redraw`) or `reconnect_grace` ends it.
- The rules (limits, idle, lifetime, notices, reconnection) are `web.sessions.SessionManager`'s; a timer asks it
  what is due every `TICK` seconds and ends processes accordingly.

No access log is kept. The server never logs a password, a ticket or a cookie.

## Contents

[`HOOK_MARK`](#hook_mark), [`LOGIN_MODULE`](#login_module), [`ROLE_ENV`](#role_env), [`TICK`](#tick), [`HostedServer`](#class-hostedserver), [`Relay`](#class-relay), [`driver_env`](#driver_env), [`hosted_page`](#hosted_page), [`login_command`](#login_command)

### `HOOK_MARK`

`'_turboframe_login_hook'`

### `LOGIN_MODULE`

`'turboframe.ui.login'`

### `ROLE_ENV`

`'TURBOFRAME_WEB_ROLE'`

### `TICK`

`1.0`

### class `HostedServer`

```python
class HostedServer
HostedServer(argv: Sequence[str], config: HostedConfig, *, title: str | None = None, authenticator: YamlAccounts | None = None, login_argv: Sequence[str] | None = None, hosted_env: Iterable[str] = (), clock: Callable[[], float] = <built-in function monotonic>, wall: Callable[[], float] = <built-in function time>, backend: isolation.Backend | None = None)
```

Serve `argv` (the application's command, started once per tab) to the accounts of `config`.

`authenticator` (`YamlAccounts` by default) and `login_argv` (`login_command()`) are for tests and for applications that bring their own; `clock` drives the session rules. `hosted_env` names environment variables the application needs (`launch(hosted_env=...)`).

- **`make_app() -> web.Application`**
- **`async index(request: web.Request) -> web.StreamResponse`**
- **`async static(request: web.Request) -> web.StreamResponse`**
- **`async auth(request: web.Request) -> web.StreamResponse`**: `{"ticket": T}`: the ticket, once, for the cookie.
- **`async logout(request: web.Request) -> web.StreamResponse`**: End this browser's sign-in and every tab of it; the cookie is cleared even if it had ended already.
- **`async login_socket(request: web.Request) -> web.StreamResponse`**
- **`async session_socket(request: web.Request) -> web.StreamResponse`**
- **`context(current: SignIn, workspace_root: Path, home: Path) -> HostingContext`**: The context a session of `current` gets, with the paths as it sees them.
- **`session_command(current: SignIn, size: tuple[int, int]) -> tuple[dict[str, str], Folders, Path]`**: The environment, the account's folders and the workspace root for a new session of `current` (the paths as the session will see them: inside the sandbox when there is one).
- **`async tick() -> None`**: Act on what the session rules say is due now.
- **`ssl_context() -> ssl.SSLContext | None`**: The server's own TLS (`server.tls`): TLS 1.2 or later, the file's certificate and key.
- **`check() -> None`**: Before binding: the isolation backend's trial (11.2, rule 5). `isolation.IsolationUnavailable` with the reason: the server does not start rather than run sessions unconfined.
- **`async start() -> None`**
- **`async stop() -> None`**
- **`describe() -> list[str]`**: What the server says when it starts: where, how many workspaces and accounts, what programs may do.
- **`async run() -> None`**: Serve until Ctrl+C or SIGTERM.
- **`serve() -> None`**: `run()` until stopped; `OSError` when the address cannot be bound, `isolation.IsolationUnavailable` when the configured isolation does not work here.

### class `Relay`

```python
class Relay
Relay(proc: Any, *, on_meta: Callable[[dict], Any] | None = None, resizable: bool = True)
```

One process speaking Textual's web protocol, and the page it is attached to (or none: detached, its output dropped). `on_meta` gets every meta packet but `exit` and `open_url`; nothing else reaches the page.

- **`start() -> None`**
- **`async to_page(message: Any) -> None`**
- **`async write_meta(data: dict) -> None`**
- **`async handle(message: str) -> None`**: A message from the page: `["stdin", text]`, `["resize", {...}]`, `["focus"]`, `["blur"]`, `["ping", value]`; anything else is ignored. Nothing from the page becomes a meta type of its choosing.
- **`async stop(*, grace: float = 5.0) -> None`**: Ask the process to quit; kill it, and what it started, if it has not after `grace` seconds.

### `driver_env`

```python
def driver_env(cols: int, rows: int) -> dict[str, str]
```

What a login context's or a session's process needs to speak the web protocol through TurboFrame's driver.

### `hosted_page`

```python
def hosted_page(title: str, res: tuple[int, int] | None, state: str) -> str
```

The page: a terminal, in `login` or `app` state (the client connects to /ws/login or /ws).

### `login_command`

```python
def login_command() -> list[str]
```

The login context's command: the server's own interpreter, isolated (`-I`: no current folder, no `PYTHON*` variables, no user site-packages), running TurboFrame's login module only. A frozen executable is the application itself: it runs its login hook (`ROLE_ENV=login`) and refuses without one.
