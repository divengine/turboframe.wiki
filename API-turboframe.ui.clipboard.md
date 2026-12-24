# `turboframe.ui.clipboard`

Source: [turboframe/ui/clipboard.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/ui/clipboard.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

The system's clipboard, besides the terminal's (#18).

Textual copies with `App.copy_to_clipboard`: it keeps the text for its own pastes and asks the terminal to put it on the clipboard (OSC 52). Many terminals ignore that request (the Windows console host, most terminals over SSH by default, several Linux ones), and Textual's paste only knows what Textual itself copied. This module adds the computer's own clipboard, with what the system already has and no new dependency:

- Windows: the clipboard API (`ctypes`);
- macOS: `pbcopy` and `pbpaste`;
- Linux and the BSDs: `wl-copy`/`wl-paste` under Wayland, else `xclip` or `xsel` under X.

`system_copy(text)` and `system_paste()` use it directly (False and None when there is none). `ClipboardMixin`, before `DesktopApp` in an application's bases, makes every copy (a `TextArea`'s Ctrl+C, the hex viewer's, `copy_to_clipboard`) also reach the system's clipboard, and every paste in a `TextArea` read it, so text goes to and comes from other programs. In the web mode and the hosted web mode it does nothing more than Textual: the clipboard of the computer serving the application is not the user's.

`ClipboardMixin.clipboard_route()` says which way a copy goes, for a status line or a message (#22): `system` (the computer's clipboard), `terminal` (OSC 52 only: a terminal may ignore it, and a paste gives back what was copied in the application) or `browser` (the web modes, through the browser's clipboard).

## Contents

[`ROUTES`](#routes), [`ClipboardMixin`](#class-clipboardmixin), [`system_copy`](#system_copy), [`system_paste`](#system_paste), [`system_tools`](#system_tools)

### `ROUTES`

`('system', 'terminal', 'browser')`

### class `ClipboardMixin`

```python
class ClipboardMixin
```

Copies also go to the system's clipboard, and a `TextArea`'s paste reads it (not in the web modes).

- **`uses_system_clipboard() -> bool`**: Whether the computer's clipboard is the user's: not in the web mode nor the hosted one.
- **`clipboard_route() -> str`**: Where a copy goes (one of `ROUTES`): `browser` in the web modes; `system` where the computer's clipboard can be used (Windows, or a copy and a paste program found); else `terminal`, OSC 52 alone.
- **`copy_to_clipboard(text: str) -> None`**
- **`clipboard`** (property): What a paste inserts: the system's clipboard when it can be read, else what was last copied here.

### `system_copy`

```python
def system_copy(text: str) -> bool
```

Put `text` on the computer's clipboard; False when there is no way to (or it failed).

### `system_paste`

```python
def system_paste() -> str | None
```

The text on the computer's clipboard, or None when there is none or no way to read it.

### `system_tools`

```python
def system_tools() -> tuple[list[str], list[str]] | None
```

The programs that copy and paste here, as (copy command, paste command), or None. On Windows: None (the API is used instead).
