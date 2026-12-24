# `turboframe.ui.console`

Source: [turboframe/ui/console.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/ui/console.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

The console's view and window, and the mixin that opens local consoles (docs/console.md, 4.5 and 5).

- `ConsoleView` draws an emulator's cells and turns Textual's keys, mouse and pastes into calls to a
  `ConsoleSession`. It knows no engine and no channel: it gets its session from `session_factory(cols, rows)`,
  called once it knows its size, so the program starts with the right one.
- `ConsoleWindow` is a desktop window holding one view; closing it always closes the session.
- `ConsoleMixin` gives a `DesktopApp` a New console command (`CM_NEW_CONSOLE`) that opens the user's shell
  in a local console, with hooks for what runs and where. In web mode it is offered only when the application
  sets `CONSOLE_IN_WEB` (docs/console.md, 6.1: whoever has the browser's session has a shell).

Keys: every key goes to the program but the desktop key (`ConsoleView.DESKTOP_KEY`, Ctrl+] by default), which gives the keyboard back to the desktop (F10, the menus, Alt+number) until the console is clicked or focused again. Shift+PageUp and Shift+PageDown scroll the history; the wheel scrolls it too, unless the program asked for the mouse. With Shift, the mouse always selects; a selection is copied to the clipboard when the button is released.

## Contents

[`CM_NEW_CONSOLE`](#cm_new_console), [`ConsoleMixin`](#class-consolemixin), [`ConsoleView`](#class-consoleview), [`ConsoleWindow`](#class-consolewindow), [`SessionFactory`](#sessionfactory), [`local_session`](#local_session)

### `CM_NEW_CONSOLE`

`10307`

### class `ConsoleMixin`

```python
class ConsoleMixin
```

Local consoles, mixed into a `DesktopApp`: the menu entry of `console_menu_items()`, and `console_command(command)` from the application's command worker (or `await self.open_console()`).

The hooks have defaults: the user's shell, in the application's `folder`, with the application's environment; the window placed where the desktop puts a new one.

- **`console_argv() -> list[str] | None`**: What a new console runs: None for the user's shell (`console.local.default_shell`).
- **`console_cwd() -> Path | None`**: Where it runs: the application's `folder` by default.
- **`console_env() -> Mapping[str, str] | None`**: Its environment: None for the application's own.
- **`console_title() -> str`**
- **`place_console(window: ConsoleWindow) -> None`**: Put a new console window on the desktop (an application places it as it likes).
- **`console_offered() -> bool`**: Whether New console is offered: always natively; in web mode only with `CONSOLE_IN_WEB`; in a hosted session also only when it may run programs (docs/multiuser-web.md, 9), whatever `CONSOLE_IN_WEB` says.
- **`console_menu_items() -> list[MenuItem]`**: The menu entry, or nothing where the console is not offered.
- **`async open_console(title: str | None = None) -> ConsoleWindow | None`**: A new console running `console_argv()`; None where the console is not offered.
- **`async console_command(command: int) -> bool`**: Run `CM_NEW_CONSOLE` (from a worker); False for another command.

### class `ConsoleView`

```python
class ConsoleView(Widget)
ConsoleView(session_factory: SessionFactory, **kwargs)
```

A terminal's screen in a widget: the cells of a session's emulator, and the user's input for its program.

- **`async close_session() -> None`**: End the program (idempotent).
- **`scroll_history(rows: int) -> None`**: Look `rows` further into the history (negative: towards the bottom).
- **`async confirm_paste(text: str) -> bool`**: Ask before a paste that would press Enter by itself; awaited before anything is sent.
- **`selected_text() -> str`**: The selected text, a line per row, trailing spaces removed.

### class `ConsoleWindow`

```python
class ConsoleWindow(TVWindow)
ConsoleWindow(title: str, session_factory: SessionFactory, *, close_when_ended: bool = False, **kwargs)
```

A desktop window with one console. Closing it closes the session; `close_when_ended` closes it when the program ends (else it stays, to read, saying how the program ended).


### `SessionFactory`

`_CallableGenericAlias`

### `local_session`

```python
def local_session(argv: Sequence[str] | None = None, *, cwd: str | Path | None = None, env: Mapping[str, str] | None = None, scrollback: int = 1000) -> SessionFactory
```

A session factory for a local program (`console.local`) on pyavt (`console.avt`): both come with the `console` extra, and are imported only when the console opens.
