# `turboframe.web.auth`

Source: [turboframe/web/auth.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/web/auth.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

Accounts and sign-in for the hosted web mode (docs/multiuser-web.md, 5).

- `hash_password` and `needs_rehash`: Argon2id with RFC 9106's second recommended parameters (3 passes,
  64 MiB, 4 lanes), the only hashes the configuration accepts.
- `YamlAccounts`: the authenticator of v0.5.0, over the configuration's accounts. An unknown, disabled or
  workspace-less account is verified against a dummy hash, so it costs what a wrong password costs, and every
  failure is the same `None` (shown as `WRONG`). `authenticate_async` runs at most two verifications at
  once in worker threads (64 MiB each), so sign-ins cannot exhaust the server's memory.
- `LoginThrottle`: failures per account and per client address in `login.window`; past `login.attempts`
  either one is refused for `login.lockout`, and every failure waits a little longer.
- `client_address`: the peer, or `X-Forwarded-For`'s last entry only behind a proxy on loopback.
- `sign_in`: the four together, and the one log line a sign-in leaves (account id, address, time, result).

Needs the `hosted` extra (argon2-cffi).

## Contents

[`WRONG`](#wrong), [`Authenticator`](#class-authenticator), [`Identity`](#class-identity), [`LoginThrottle`](#class-loginthrottle), [`YamlAccounts`](#class-yamlaccounts), [`client_address`](#client_address), [`hash_password`](#hash_password), [`needs_rehash`](#needs_rehash), [`sign_in`](#sign_in)

### `WRONG`

`'Wrong user name or password.'`

### class `Authenticator`

```python
class Authenticator(Protocol)
Authenticator(*args, **kwargs)
```

- **`authenticate(username: str, password: str) -> Identity | None`**

### class `Identity`

```python
class Identity
Identity(id: str, name: str, workspaces: tuple[str, ...])
```


### class `LoginThrottle`

```python
class LoginThrottle
LoginThrottle(policy: LoginPolicy, *, clock: Callable[[], float] = <built-in function monotonic>)
```

Failed sign-ins per account and per client address. `allowed()` before checking a password; `failed()` after a failure (the seconds to wait before answering); `succeeded()` after a sign-in. Keeps at most `MAX_KEYS` keys, the oldest dropped first, so made-up user names cannot fill memory.

- **`allowed(username: str, address: str) -> bool`**
- **`failed(username: str, address: str) -> float`**
- **`succeeded(username: str, address: str) -> None`**: A sign-in clears its account's failures; the address keeps its own (one's own account does not reset an address that is guessing others').

### class `YamlAccounts`

```python
class YamlAccounts
YamlAccounts(accounts: Mapping[str, Account], *, using: PasswordHasher | None = None)
```

The configuration's accounts as an `Authenticator`. `authenticate` blocks for an Argon2id verification (a tenth of a second or more, on purpose); a server calls `authenticate_async`.

- **`from_config(cls, config: HostedConfig) -> YamlAccounts`**
- **`knows(username: str) -> bool`**: Whether an account of that id exists (for the log line only; never shown to the user).
- **`authenticate(username: str, password: str) -> Identity | None`**
- **`async authenticate_async(username: str, password: str) -> Identity | None`**: `authenticate` in one of `WORKERS` threads: more sign-ins at once wait their turn.
- **`close() -> None`**

### `client_address`

```python
def client_address(peer: str, forwarded_for: str | None = None, *, behind_proxy: bool = False) -> str
```

The address the throttle counts: the peer's, or behind a proxy on loopback (`server.behind_proxy`) the last entry of `X-Forwarded-For`, the one the proxy added. Anything that is not an IP address is ignored, so a header cannot name a key of its own.

### `hash_password`

```python
def hash_password(password: str, *, using: PasswordHasher | None = None) -> str
```

The Argon2id hash of `password`, as the accounts file keeps it. The password itself is never kept.

### `needs_rehash`

```python
def needs_rehash(hashed: str) -> bool
```

True when `hashed` was made with other parameters than today's (`config check` reports it; the server never rewrites the file).

### `sign_in`

```python
async def sign_in(accounts: YamlAccounts, throttle: LoginThrottle, username: str, password: str, address: str) -> Identity | None
```

A sign-in from `address`: refused while the account or the address is locked, else the password checked, a failure delayed and counted. `None` means `WRONG` to the user, whatever happened. Logs one line: the account id (only if it exists, so a password typed as a user name is never logged), the address and the result.
