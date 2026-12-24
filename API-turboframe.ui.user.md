# `turboframe.ui.user`

Source: [turboframe/ui/user.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/ui/user.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

The User menu of a hosted session (docs/multiuser-web.md, 8.2), and what a hosted session answers the server.

`DesktopApp` adds the menu, last before Help, only when `turboframe.hosting.current()` is not None; the application does nothing for it. Natively and in the local web mode nothing changes.

- **Profile...**: the account's name and id, the workspace, when the sign-in started and when it ends, and what
  the isolation enforces.
- **Logout**: this tab's editors close as quitting does (`close_all`: Cancel stays signed in); the server asks the
  sign-in's other tabs what they have not saved (2 seconds each); if any has something, a dialog lists it, with
  Cancel first; then the server ends the sign-in and every tab of it.
- The server's `turboframe-notice` (five minutes before the sign-in's lifetime ends) becomes a notification, and
  its `turboframe-unsaved?` is answered from `unsaved_documents()` (an application's, or the dirty editors').

## Contents

[`CM_LOGOUT`](#cm_logout), [`CM_PROFILE`](#cm_profile), [`LOGOUT_WAIT`](#logout_wait), [`add_user_menu`](#add_user_menu), [`logout`](#logout), [`logout_text`](#logout_text), [`on_hosted_meta`](#on_hosted_meta), [`profile_text`](#profile_text), [`show_profile`](#show_profile), [`unsaved_documents`](#unsaved_documents)

### `CM_LOGOUT`

`10317`

### `CM_PROFILE`

`10316`

### `LOGOUT_WAIT`

`5.0`

### `add_user_menu`

```python
def add_user_menu(menu: Menu) -> Menu
```

`menu` with the User menu last before Help (or last).

### `logout`

```python
async def logout(app: Any) -> None
```

The Logout command: this tab's editors, the other tabs' question, then the server ends the sign-in.

### `logout_text`

```python
def logout_text(tabs: list[dict], *, stale: bool = False) -> str
```

The question of 8.2, from the other tabs' answers.

### `on_hosted_meta`

```python
def on_hosted_meta(app: Any, kind: str, data: dict) -> None
```

The server's packets a hosted session answers: the lifetime notice, the question about unsaved documents, and the answer to this tab's logout check.

### `profile_text`

```python
def profile_text(ctx: HostingContext) -> str
```

### `show_profile`

```python
async def show_profile(app: Any) -> None
```

### `unsaved_documents`

```python
def unsaved_documents(app: Any) -> list[str]
```

The titles of what `app` has not saved: its own `unsaved_documents()`, or its dirty editors.
