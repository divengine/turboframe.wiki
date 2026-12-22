# Windows and Layout

The desktop's windows: windows docked at a side, split panes, tabbed documents, Window > List, Tile and Cascade beside the docked windows, every window kept inside a smaller terminal, and the layout kept between runs.

| | |
|---|---|
| Use it for | many windows on one desktop; a docked window (an explorer, a log) that the others arrange around; two views side by side in one window; several documents in one window; users who come back to the windows where they left them |
| Import | `from turboframe.ui.windowlist import CM_WINDOW_LIST, choose_window`, `from turboframe.ui import layout`, `from turboframe.ui.panes import Split`, `from turboframe.ui.tabs import TabbedWindow` |
| Needs | nothing beyond TurboFrame |
| Example | [examples/workspace/workspace_desk.py](https://github.com/divengine/turboframe/blob/main/examples/workspace/workspace_desk.py); the catalog offers Window > List (Alt+0) and has a scenario for it |

![The Index docked at the left, the Messages at the bottom, a split Outline and a Documents window with tabs between them](images/workspace.png)

## What the desktop already does

Nothing to write for these, in any `DesktopApp`:

- **A smaller terminal.** When the desktop gets smaller, every window is moved back inside it, and made smaller when it is larger than the desktop. No window is left out of reach, its close and zoom icons included. A zoomed window follows the desktop as before.
- **Tile and Cascade** (`app.desktop.tile()`, `app.desktop.cascade()`) arrange only the tileable windows, in the room the others leave. A window without `OptionFlag.TILEABLE` stays where it is: that is how a docked window works. Cascade staggers them in their stacking order, the one on top last.
- **The focus comes back** to the control it was in when a window is brought up again, and when the window above it closes. While a menu is open the keys stay in the menu: the window on top gets the focus when the menu closes (v0.6.1).

## Docked windows

```python
self.desktop.dock(explorer, "left", 24)      # 24 columns, as tall as the desktop less the bottom docks
self.desktop.dock(messages, "bottom", 6)     # 6 rows, as wide as the desktop
self.desktop.undock(messages)                # it stays where it is; Tile and Cascade take it again
self.desktop.docked_side(explorer)           # "left", or None
```

A docked window stays at its side whatever the desktop's size. The user may resize it: the new size is kept. Several windows docked on one side go next to each other, in the order they were docked. Tile and Cascade arrange the other windows in the room left.

## Split panes

```python
class OutlineWindow(TVWindow):
    def compose_content(self):
        yield Split(Outline(), Editor(), size=22)                          # side by side, the first 22 wide
        # Split(Editor(), Log(), vertical=True, ratio=0.7)                 # one above the other, 70 % on top
```

The mouse drags the line between the panes; `split.move_divider(2)` and `split.move_divider(-2)` move it from a command (the example gives them Alt+Right and Alt+Left). `split.set_size(cells)` sets the first pane's size. Each move posts `Split.Moved`. Neither pane gets fewer than `minimum` cells (3), a `Split` may hold another one, and when the window changes size the first pane keeps its share.

## Tabbed documents

```python
window = TabbedWindow("Documents")
app.insert_window(window)
await window.tabs.add(editor, "notes.txt")       # key: the title, or key=...
window.tabs.activate("notes.txt")
await window.tabs.close("notes.txt")
```

The tabs are a row above the documents, in the window's colours, the one shown in reverse. A click on a tab, Ctrl+PgDn and Ctrl+PgUp change the document, and the focus goes into it. When the tabs do not fit, the row scrolls to keep the active one whole. `set_title(key, title)` changes a tab (a mark for unsaved changes). The application hears `DocumentTabs.Activated` and `DocumentTabs.Closed`.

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
- A docked window stays docked, at the size in the layout. The documents in a tabbed window are the application's to open again.
- A window that is not in the layout keeps its place; a key with no window is skipped.
- A layout saved in a larger terminal is fitted to the smaller one.
- Anything `restore` does not understand (another version, bad numbers) is left alone: it returns the windows it placed, an empty list when none.

## Native, composed, extended

| | |
|---|---|
| Native (textual-vision) | windows, move, resize, zoom, close, stacking, `tile`, `cascade` |
| Composed | the window list (a TurboFrame dialog), the layout (a JSON store), split panes (Textual's layouts), tabbed documents (Textual's `ContentSwitcher`) |
| Extended | docking; Cascade and Tile beside the docked windows, in stacking order; keeping the windows inside a smaller desktop; a zoomed window's layout reads textual-vision's private `_pre_zoom_*` fields |

Moving and resizing a window with the keyboard (Turbo Vision's Size/Move) belongs in textual-vision.
