# `turboframe.web.sessions`

Source: [turboframe/web/sessions.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/web/sessions.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

Sign-ins, sessions, their limits and their ends, for the hosted web mode (docs/multiuser-web.md, 6.3, 6.4, 7.1).

No HTTP, no processes, no aiohttp: the server (`web.server`) asks this module what to do and does it. The clock is given, so every rule is tested with a fake one.

- **Login contexts** (7.1): `open_login()` within `max_login` (`Refused("busy")` beyond it), ended by
  `close_login()`, by a sign-in, or after `LOGIN_IDLE` without input.
- **Tickets** (6.3): `issue_ticket(login, identity, workspace)` gives the page a single-use value, valid for
  `TICKET_LIFE` seconds; `redeem(ticket)` turns it into a `SignIn` whose id goes in the cookie. A sign-in id
  is new at every sign-in.
- **Sessions** (6.4): `attach(sign_in, session_id)` takes back that tab's session only if it belongs to that
  sign-in and is detached; otherwise it starts a new one within `max_per_user` and `max_total`. An attached
  session is never taken over. `detach()` starts its `reconnect_grace`.
- **Ends**: `tick()` returns what happened since the last call: sessions ended (`idle`, `lifetime`,
  `grace`), notices due five minutes before the lifetime ends, login contexts ended. `logout()` and
  `revoke()` end a sign-in (or an account's) and return the sessions to end.

Ids and tickets are random (`secrets`), and the server keeps only their SHA-256: a value read from memory or a log cannot be replayed, and looking one up does not compare it byte by byte.

## Contents

[`LOGIN_IDLE`](#login_idle), [`NOTICE_BEFORE`](#notice_before), [`TICKET_LIFE`](#ticket_life), [`Ended`](#class-ended), [`LoginEnded`](#class-loginended), [`Notice`](#class-notice), [`Refused`](#class-refused), [`Session`](#class-session), [`SessionManager`](#class-sessionmanager), [`SignIn`](#class-signin)

### `LOGIN_IDLE`

`120.0`

### `NOTICE_BEFORE`

`300.0`

### `TICKET_LIFE`

`30.0`

### class `Ended`

```python
class Ended
Ended(session: Session, reason: str)
```

End this session: `reason` is `logout`, `idle`, `lifetime`, `grace` (a dropped connection not taken back) or `revoked`.


### class `LoginEnded`

```python
class LoginEnded
LoginEnded(login: str, reason: str)
```

LoginEnded(login: 'str', reason: 'str')


### class `Notice`

```python
class Notice
Notice(session: Session, ends_wall: float)
```

Tell this session that its sign-in ends at `ends_wall` (seconds since the epoch).


### class `Refused`

```python
class Refused(Exception)
Refused(code: str, message: str)
```

A login context or a session cannot start now. `code`: `busy` (login contexts), `user` (the account's limit), `ending` (the account's limit, held by closed tabs still ending), `full` (the server's); `str()` is for the user.


### class `Session`

```python
class Session
Session(id: str, sign_in: SignIn, attached: bool = True, detached_at: float | None = None, handle: Any = None, notified: bool = False)
```

One tab's application session. `id` is sent to the page (`["turboframe-session", ID]`), which keeps it in the tab's `sessionStorage`; it is not a credential. `handle` is the server's (its process).


### class `SessionManager`

```python
class SessionManager
SessionManager(policy: SessionPolicy, *, clock: Callable[[], float] = <built-in function monotonic>, wall: Callable[[], float] = <built-in function time>)
```

The server's sign-ins and sessions, under `policy`. `clock` is monotonic (`time.monotonic`); `wall` gives the time shown to the user (`time.time`).

- **`open_login() -> str`**: A new login context's id, or `Refused("busy")` past `max_login`.
- **`login_input(login: str) -> None`**
- **`close_login(login: str) -> None`**
- **`issue_ticket(login: str, identity: Identity, workspace: str) -> str`**: After a verified sign-in in `login`: the ticket the page exchanges for the cookie. The login context ends here. `KeyError` for a login context that is not open (ended, or never was).
- **`redeem(ticket: str) -> tuple[str, SignIn] | None`**: The ticket, once: a new sign-in and its id (for the cookie), or None (unknown, used, or expired).
- **`sign_in(ident: str | None) -> SignIn | None`**: The live sign-in of the cookie's id, or None.
- **`ends_wall(sign_in: SignIn) -> float`**: When the sign-in's lifetime ends, in seconds since the epoch.
- **`attach(sign_in: SignIn, session_id: str | None = None) -> tuple[Session, bool]`**: This tab's session: `(session, False)` when `session_id` names a detached session of `sign_in` (taken back), else `(new session, True)` within the limits (`Refused` otherwise). An attached session is never taken over: a duplicated tab gets a new one.
- **`detach(session: Session) -> None`**: The tab's connection dropped: the session waits `reconnect_grace` to be taken back.
- **`input(session: Session) -> None`**: Input from a tab: the sign-in is not idle.
- **`end_session(session: Session) -> None`**: The session's process ended by itself (the user quit the application): forget it.
- **`sessions() -> list[Session]`**
- **`logout(sign_in: SignIn) -> list[Ended]`**: End the sign-in and every session of it (all its tabs).
- **`revoke(account: str | None = None) -> list[Ended]`**: End every sign-in of `account`, or all of them (the server stopping).
- **`tick() -> list[Ended | Notice | LoginEnded]`**: What is due now: sign-ins idle for `idle` or past their `lifetime` end with their sessions; detached sessions past `reconnect_grace` end; each session gets one notice from `NOTICE_BEFORE` its sign-in's lifetime ends; login contexts idle for `LOGIN_IDLE` end.

### class `SignIn`

```python
class SignIn
SignIn(key: bytes, identity: Identity, workspace: str, started: float, started_wall: float, last_input: float, sessions: list[Session] = <factory>)
```

One sign-in in one browser: who, which workspace, when. The browser holds its id in the cookie; the server keeps only its digest.
