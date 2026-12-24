# `turboframe.ui.login`

Source: [turboframe/ui/login.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/ui/login.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

The login desktop of the hosted web mode (docs/multiuser-web.md, 7).

`python -I -m turboframe.ui.login` (or a frozen executable's login hook): a TurboFrame desktop with no menu bar and no status line, in the application's theme, and centred on it the Login dialog: Username, Password (masked) and Login. It runs **none of the application's code**: this module imports TurboFrame, Textual and textual-vision only, and the title and theme come from the server as data (`turboframe-login-setup`).

- Tab and Shift+Tab move, Enter signs in from either field, Escape clears.
- The user name and password go to the server as one meta packet (`turboframe-login`) through TurboFrame's web
  driver; the password is kept in memory only until the answer comes, and never written anywhere.
- A failure (or a lockout) says "Wrong user name or password." under the fields, clears the password and keeps
  the user name. An account with several workspaces then gets a second dialog to choose one.
- It keeps no settings: no colour store, nothing in a home folder.

## Contents

[`LoginApp`](#class-loginapp), [`LoginDialog`](#class-logindialog), [`WorkspaceDialog`](#class-workspacedialog), [`main`](#main), [`reason_text`](#reason_text)

### class `LoginApp`

```python
class LoginApp(DesktopApp)
LoginApp(**kwargs)
```

The login desktop: no menu bar, no status line, the Login dialog until the server signs the user in.

- **`init_menu_bar()`**
- **`init_status_line()`**
- **`async ask(username: str, password: str, workspace: str | None) -> dict`**: Send the sign-in; the server's answer (`{"ok": False, ...}`), or never on success (it ends us).
- **`async sign_in() -> None`**

### class `LoginDialog`

```python
class LoginDialog(TVDialog)
LoginDialog(*, username: str = '', message: str = '')
```

Username, Password and Login; `username` and `password` hold them after Login.

- **`end_modal(command: Command) -> None`**
- **`clear() -> None`**
- **`show_message(text: str) -> None`**: The line under the fields (a failure, or why the last session ended).
- **`valid(command: Command) -> bool`**

### class `WorkspaceDialog`

```python
class WorkspaceDialog(TVDialog)
WorkspaceDialog(choices: list[dict])
```

The account's workspaces, to choose one; `chosen` is its id after OK.

- **`valid(command: Command) -> bool`**

### `main`

```python
def main() -> None
```

### `reason_text`

```python
def reason_text(reason: str) -> str
```

Why the previous session ended, shown above the fields (`["turboframe-signed-out", reason]`).
