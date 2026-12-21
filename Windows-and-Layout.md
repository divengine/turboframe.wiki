# Windows and Layout

The desktop's windows: Window > List, Tile and Cascade beside docked windows, every window kept inside a smaller terminal, and the layout kept between runs.

| | |
|---|---|
| Use it for | many windows on one desktop; a docked window (an explorer, an index) that the others arrange around; users who come back to the windows where they left them |
| Import | `from turboframe.ui.windowlist import CM_WINDOW_LIST, choose_window`, `from turboframe.ui import layout` |
| Needs | nothing beyond TurboFrame |
| Example | [examples/workspace/workspace_desk.py](https://github.com/divengine/turboframe/blob/main/examples/workspace/workspace_desk.py); the catalog offers Window > List (Alt+0) and has a scenario for it |

![The window list over three cascaded notes, the Index docked at the left](images/workspace.png)

## What the desktop already does

Nothing to write for these, in any `DesktopApp`:

- **A smaller terminal.** When the desktop gets smaller, every window is moved back inside it, and made smaller when it is larger than the desktop. No window is left out of reach, its close and zoom icons included. A zoomed window follows the desktop as before.
- **Tile and Cascade** (`app.desktop.tile()`, `app.desktop.cascade()`) arrange only the tileable windows, in the room the others leave. A window without `OptionFlag.TILEABLE` stays where it is: that is how a docked window works. Cascade staggers them in their stacking order, the one on top last.
- **The focus comes back** to the control it was in when a window is brought up again, and when the window above it closes.

## The window list

Borland's Window > List: every window with its number, the one on top first. Type to filter; Enter brings the chosen one up.

```python
from turboframe.ui.windowlist import CM_WINDOW_LIST, choose_window

class Desk(DesktopApp):
    COMMAND_DEFS = [CommandDef(CM_WINDOW_LIST, "window.list", "~L~ist...", "alt+0", "Every window")]

    def on_command_message(self, message):
        if message.command == CM_WINDOW_LIST:
            message.prevent_default()
            self.run_worker(choose_window(self), group="window-list", exclusive=True)
```

`choose_window(app)` returns the window brought up, or `None` when cancelled. Alt+0 is the key Borland gave it.

## The layout between runs

`layout.capture(app)` returns the windows' places, sizes, zoom and stacking as plain data ready for JSON; `layout.restore(app, saved)` puts them back.

```python
from turboframe.config import JsonStore
from turboframe.ui import layout

store = JsonStore("my-app", "layout.json")

def start(self):                      # once the windows are open
    if not layout.restore(self, store.load().get("layout")):
        self.desktop.tile()           # nothing saved yet

def save_layout(self):                # on Exit, while the windows are still there
    store.save({**store.load(), "layout": layout.capture(self)})
```

- Windows are matched by `layout_key` when they have one, by title otherwise. Give windows with the same title a `layout_key`.
- A window that is not in the layout keeps its place; a key with no window is skipped.
- A layout saved in a larger terminal is fitted to the smaller one.
- Anything `restore` does not understand (another version, bad numbers) is left alone: it returns the windows it placed, an empty list when none.

## Native, composed, extended

| | |
|---|---|
| Native (textual-vision) | windows, move, resize, zoom, close, stacking, `tile`, `cascade` |
| Composed | the window list (a TurboFrame dialog), the layout (a JSON store) |
| Extended | Cascade and Tile beside the docked windows, in stacking order; keeping the windows inside a smaller desktop; a zoomed window's layout reads textual-vision's private `_pre_zoom_*` fields |

Coming next: split panes, docking and tabbed documents.
