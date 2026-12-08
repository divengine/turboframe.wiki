# Console

*New in v0.4.0.*

A terminal inside a window of your application: the user's shell, `vim`, `htop`, `git log`, a REPL. It works in
native mode and in a browser (`--web`), on Linux and Windows. The program can run locally, on a pseudo-terminal
TurboFrame starts, or come from a channel your application provides, such as an SSH session.

![Two consoles: git's log in a shell, and Python's REPL](images/console.png)

## Install

The console needs the `console` extra: [pyavt](https://github.com/asciinema/avt) (asciinema's terminal emulator,
compiled wheels) and, on Windows only, [pywinpty](https://github.com/andfoy/pywinpty) (ConPTY).

```bash
pip install "turboframe[console] @ git+https://github.com/divengine/turboframe@v0.4.0"
```

Try the example first:

```bash
python examples/console/console_desk.py              # your shell in a desktop window
python examples/console/console_desk.py -- htop      # a program instead of the shell
python examples/console/console_desk.py --web        # the same in a browser (and the web extra)
```

## Add a New console command

`ConsoleMixin` gives a `DesktopApp` a command that opens the user's shell in the application's folder:

```python
from textual import work
from textual_vision.constants import Command
from textual_vision.menus import Menu, MenuItem, SubMenu

from turboframe.ui.app import DesktopApp
from turboframe.ui.console import CM_NEW_CONSOLE, ConsoleMixin


class MyApp(ConsoleMixin, DesktopApp):
    def init_menu_bar(self) -> Menu:
        return Menu([SubMenu("~F~ile", *self.console_menu_items(), MenuItem("E~x~it", Command.QUIT, "Alt+X"))])

    def on_command_message(self, message) -> None:
        if message.command == CM_NEW_CONSOLE:
            message.stop()
            self.run_command(message.command)

    @work(group="command")
    async def run_command(self, command: int) -> None:
        await self.console_command(command)  # True once handled
```

Hooks, each with a default you may override:

| Hook | Default |
|---|---|
| `console_argv()` | None: the user's shell (`$SHELL`, or `%COMSPEC%` on Windows) |
| `console_cwd()` | the application's `folder` |
| `console_env()` | the application's environment (`TERM` is set to `xterm-256color`) |
| `console_title()` | "Console" |
| `place_console(window)` | where the desktop puts a new window |

`await self.open_console()` opens one from your own code.

## Run another program

A `ConsoleWindow` takes a *session factory*, called once the window knows its size, so the program starts with
the right one:

```python
from turboframe.ui.console import ConsoleWindow, local_session

window = ConsoleWindow("Python", local_session(["python3", "-q"], cwd=folder), number=app.free_number())
app.insert_window(window)
```

`ConsoleWindow(..., close_when_ended=True)` closes the window when the program ends; by default it stays and says
"The program ended with status 0." so the user can read the output. `local_session(..., scrollback=1000)` sets the
history's length.

## Feed it from your own channel

A channel is anything with four methods: `async read() -> bytes` (`b""` at the end), `write(data)`,
`resize(cols, rows)` and `async close()`, plus an optional `exit_status`. TurboFrame knows nothing about what is
behind it and depends on no SSH library. An SSH session from your application, for example:

```python
from turboframe.console.avt import AvtEmulator
from turboframe.console.session import ConsoleSession


async def ssh_console(cols: int, rows: int) -> ConsoleSession:
    channel = await MySshChannel.open(host, user, cols=cols, rows=rows)  # your code
    return ConsoleSession(channel, AvtEmulator(cols, rows))

app.insert_window(ConsoleWindow(f"{user}@{host}", ssh_console, number=app.free_number()))
```

`turboframe.console.channel.FakeChannel` is a channel for your tests: `give()` what the program prints, `take()`
what was typed, `end()` or `fail()` it.

## What the user does

| Key or gesture | In a console |
|---|---|
| Any key: Ctrl+C, F10, Tab, Alt+letters included | goes to the program |
| Ctrl+] | gives the keyboard back to the desktop (menus, F10, Alt+number) until the console is clicked or focused |
| Shift+PageUp, Shift+PageDown, the wheel | scroll the history (the wheel goes to the program when it asked for the mouse); new output returns to the bottom |
| The mouse | goes to the program when it asked for it; otherwise, or with Shift, it selects, and the selection is copied to the clipboard on release |
| Paste | sent as typed; a paste with a line break (it would press Enter) asks first, unless the program asked for bracketed paste; one too large is refused |

Closing the window ends the program and what it started. Keys typed before the program has started are kept and
sent when it has. The colours follow the theme: every palette has the console's roles (`$tf-console-*`).

To change the desktop key, set `ConsoleView.DESKTOP_KEY` (a Textual key name, `"ctrl+right_square_bracket"` by
default).

## In web mode the console is a shell

In web mode the console runs in the browser, so **whoever has the browser's session has a shell on this machine,
as the user who started the server**. The address the server prints, and the session cookie afterwards, become
credentials for a shell. For that reason `ConsoleMixin` offers New console in web mode only when your application
sets `CONSOLE_IN_WEB = True` (False by default), and it never opens a console by itself. The web mode's own
protections still apply (this machine only, an address that opens once, `Host` and `Origin` checks), but they do
nothing against what already acts as you in the browser or on the machine, or against a port forwarded with SSH.
See [[Web Mode]].

## Frozen applications (PyInstaller)

Collect the emulator, and pywinpty on Windows:

```bash
pyinstaller --onefile --collect-all turboframe --collect-all textual --collect-all textual_vision \
            --collect-all avt app.py                     # Windows: also --collect-all winpty
```

This is checked in CI on Linux and Windows with `examples/console`. A binary with the console carries the Rust
parts compiled into pyavt and pywinpty, and must ship their license texts (MIT, Zlib, Unicode-3.0, Apache-2.0):
the lists are in
[docs/third-party.md](https://github.com/divengine/turboframe/blob/main/docs/third-party.md#the-console-in-a-frozen-binary).

## Limits

- Joined emoji and combining marks with no composed form may take more cells than in other terminals (pyavt's
  measure).
- On Windows in native mode, Ctrl+Space is not sent: Textual's Windows driver reports Shift and Ctrl pressed alone
  as the same character.
- In web mode the browser keeps some keys (Ctrl+W, Ctrl+T, Ctrl+N, Ctrl+Tab).
- A console lives as long as its window: nothing is kept after the application ends.
- macOS is not tested.

## Troubleshooting

| What you see | Why | What to do |
|---|---|---|
| "The program could not start: no such program: ..." | the program is not on the `PATH` the console was given | use a full path, or pass `env` with the right `PATH` |
| "The program could not start: No module named 'avt'" | the `console` extra is not installed | `pip install "turboframe[console] @ ..."` |
| No New console in the menu in web mode | `CONSOLE_IN_WEB` is False (the default) | read the section above before setting it |
| The keys go to the program, not the menu | the console has the keyboard | Ctrl+] gives it to the desktop |
| A full-screen program draws at the wrong size | it ignores the resize signal | press a key, or restart it; most programs redraw on SIGWINCH |

How it is built and why: [docs/console.md](https://github.com/divengine/turboframe/blob/main/docs/console.md).
The reference: [`turboframe.ui.console`](API-turboframe.ui.console), [`turboframe.console`](API-turboframe.console)
and its modules.
