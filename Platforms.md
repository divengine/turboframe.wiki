# Platforms

| Platform | Status | In CI |
|---|---|---|
| **Linux** | supported | required: Python 3.11 and 3.12, the real-terminal tests |
| **Windows** | supported | required: Python 3.12, the real-terminal tests |
| macOS | deferred: untested | a workflow that runs only by hand |

The [[Web Mode]] (`--web`) is tested in Chromium on Linux and Windows in CI, from source and as a one-file PyInstaller executable. So is the [[Console]]: a PTY on Linux, ConPTY on Windows, in a real terminal, in Chromium and frozen.

A pull request to TurboFrame is merged only when Linux and Windows pass.

## Linux

The reference platform. What only Linux has:

- a process your application started gets SIGTERM from the kernel when your application dies, even when it is killed (`PR_SET_PDEATHSIG`);
- `group=True` starts a process in a session of its own, so it has no terminal to ask on, and a timeout or a cancel ends its whole process group.

Settings go to `$XDG_CONFIG_HOME/<app>` (`~/.config/<app>`), and folders are watched through inotify, whose per-user limit (`fs.inotify.max_user_watches`) a folder can hit: the explorer then says so once.

Any terminal with a monospace font works. Over SSH and in tmux, the terminal often does not say it can show true colour (`COLORTERM` is lost): choose the colour depth in Options > Colors, or pass `colors="truecolor"`. See [[Themes and Colors]].

## Windows

Windows Terminal is recommended; the old console works with 16 colours. A process your application started is tracked and killed when your application closes or exits, but not when it is killed outright: Windows has no equivalent of `PR_SET_PDEATHSIG` here. `group=True` has no effect.

Settings go to `%APPDATA%\<app>` (`JsonStore`, unless `appdata=False`; see [[Settings and Recent Files]]). Folders are watched through ReadDirectoryChangesW (see [[Files]]). Windows Terminal keeps Ctrl+Shift+P for itself: bind the command palette to Ctrl+P and Alt+P (see [[Command Palette]]).

## macOS

Deferred: macOS is not tested, and problems found there are not being fixed for now. The code is portable, and the applications TurboFrame comes from have run on macOS. What is written for it (folder watching through FSEvents, Option+digit as Alt+digit, see [[The Desktop]]) is untested.

See also: [[Troubleshooting]].
