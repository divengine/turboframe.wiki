# `turboframe.ui.windowlist`

Source: [turboframe/ui/windowlist.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/ui/windowlist.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

Borland's Window > List (Alt+0): the desktop's windows, the one on top first, each with its number; type to filter, Enter (or OK) brings the one under the bar up.

From a worker:

```python
await choose_window(app)          # the window brought up, or None
```

An application offers it as a command: `CM_WINDOW_LIST` (in TurboFrame's range), Alt+0 as Borland had it, `CommandDef(CM_WINDOW_LIST, "window.list", _("~L~ist..."), "alt+0", ...)` with `turboframe.ui.commands`.

## Contents

[`CM_WINDOW_LIST`](#cm_window_list), [`WindowListDialog`](#class-windowlistdialog), [`choose_window`](#choose_window), [`window_line`](#window_line)

### `CM_WINDOW_LIST`

`10308`

### class `WindowListDialog`

```python
class WindowListDialog(TVDialog)
WindowListDialog(windows: list[Window])
```

The windows (`windows`, the one on top first); `chosen` is the window chosen, None until then.

- **`accept(index: int) -> None`**
- **`valid(command: Command) -> bool`**

### `choose_window`

```python
async def choose_window(app) -> Window | None
```

The window list, then the window chosen brought up (`app.raise_window`). Call from a worker.

### `window_line`

```python
def window_line(window: Window) -> str
```

A window's line: its number (Alt+number brings it up) and its title.
