# `turboframe.ui.desktop`

Source: [turboframe/ui/desktop.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/ui/desktop.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

The desktop and its bars: F10 opens the first menu; the status line shows a hint, or a spinner while something runs in the background (Find in files over a large tree); Window > Tile arranges the windows beside the ones docked at a side (the explorer), and so does Cascade; `dock()` keeps a window against the left, right or bottom edge whatever the desktop's size; when the desktop gets smaller, every window is kept inside it. The window brought up (raised, clicked, the one left when another closes) gets back the widget that had the focus in it. With the application's commands (`turboframe.ui.commands`) a menu greys what cannot run when it opens, the status line shows the hint of the item under the bar, and the status line's keys run only what can run.

## Contents

[`DOCK_SIDES`](#dock_sides), [`FRAMEWORK_COMMANDS`](#framework_commands), [`SPINNER`](#spinner), [`DeskTop`](#class-desktop), [`DropMenuBar`](#class-dropmenubar), [`HintStatusLine`](#class-hintstatusline), [`check_commands`](#check_commands), [`focus_target`](#focus_target), [`remember_focus`](#remember_focus), [`restore_focus`](#restore_focus)

### `DOCK_SIDES`

`('left', 'right', 'bottom')`

### `FRAMEWORK_COMMANDS`

`range(10256, 11256)`

### `SPINNER`

`'|/-\\'`

### class `DeskTop`

```python
class DeskTop(DeskTop)
DeskTop(*args, **kwargs)
```

textual-vision's desktop, whose `tile()` without a region leaves the docked windows uncovered.

A window is docked when it is shown, not tileable (the application keeps it out of tiling: the explorer, `ExplorerWindow`), not zoomed, and against the desktop's left or right edge. `DesktopApp` uses this desktop (`init_desktop`). `dock()` does it for the application, and keeps the window there.

- **`dock(window: Window, side: str = 'left', size: int = 24) -> None`**: Keep `window` against the desktop's `side` (`DOCK_SIDES`: left or right, as tall as the desktop less the bottom docks; bottom, as wide as the desktop), `size` columns wide (rows tall at the bottom), whatever the desktop's size. Tile and Cascade arrange the other windows in the room left; the user may still resize it, and the new size is kept. Docked windows on the same side go side by side, in the order they were docked.
- **`undock(window: Window) -> None`**: Let `window` go: it stays where it is, and Tile and Cascade arrange it again.
- **`docked_side(window: Window) -> str | None`**: The side `window` is docked at, or None.
- **`arrange_docked() -> None`**: Put each docked window back at its side (the desktop's size changed, one was docked, shown or hidden). A docked window the user resized keeps the size given.
- **`tile_region() -> Region`**: The part of the desktop that Window > Tile arranges: all of it, less the docked windows' room (`dock()`, and a window kept out of tiling against the left or right edge, as the explorer was).
- **`tile(region: Region | None = None) -> None`**: Arrange the tileable windows in a grid over `region`, by default `tile_region()`.
- **`cascade(region: Region | None = None) -> None`**: Stagger the tileable windows over `region` (by default `tile_region()`, beside the docked ones), bottom to top: the one on top stays on top, the furthest down and right. textual-vision's own takes every window, the docked ones too, in the order they were mounted.
- **`on_resize(event: events.Resize) -> None`**: The docked windows go back to their sides; a smaller terminal (or browser tab) keeps every window inside the desktop.
- **`fit_windows() -> None`**: Move each window that sticks out back inside the desktop, and shrink one larger than it: its title bar, close and zoom icons stay where a click reaches them. A zoomed window follows the desktop by itself; the docked ones go back to their sides (`arrange_docked`).
- **`remove_window(window: Window) -> None`**: Before a window with the focus goes, the focus moves to where it was in the window left on top: once the window is gone, Textual would give it to the first widget it finds.

### class `DropMenuBar`

```python
class DropMenuBar(MenuBar)
```

F10 opens the first menu right away.

textual-vision only highlights the bar, leaving keyboard focus in the editor, which then eats Enter and the arrows. With the drop-down open, focus is in the menu and Left/Right still walk the bar.

- **`activate() -> None`**
- **`deactivate() -> None`**: The menu closes. The window on top gets the focus where it had it, unless the focus is in it already or a dialog is over it: a restore skipped while the menu was open is not lost (#135). A command the menu ran decides after that (its focus moves and dialogs come later).
- **`open_first() -> None`**
- **`tv_handle_key(event: events.Key) -> bool`**

### class `HintStatusLine`

```python
class HintStatusLine(StatusLine)
HintStatusLine(*args, **kwargs)
```

Status line with a free-form hint on the right (language / dialect).

While something runs in the background (a render, a language server starting) a spinner and what is running take the hint's place.

- **`hint(help_ctx: int) -> str`**
- **`set_menu_hint(text: str | None) -> None`**: The hint of the menu item under the bar (None: the menu closed, the application's hint again).
- **`tv_handle_key(event: events.Key) -> bool`**: An item's key runs its command only when the application's commands say it can run now.
- **`set_hint(text: str) -> None`**
- **`start_busy(label: str) -> int`**
- **`relabel_busy(token: int, label: str) -> None`**
- **`stop_busy(token: int) -> None`**

### `check_commands`

```python
def check_commands(values) -> None
```

Raise ValueError when an application command falls in `FRAMEWORK_COMMANDS` or two are equal.

### `focus_target`

```python
def focus_target(window: Window)
```

Where the focus goes in `window`: the widget that last had it there, else the first that takes it.

### `remember_focus`

```python
def remember_focus(widget) -> None
```

Note `widget` as the one with the focus in its window (`DesktopApp` calls it on each focus).

### `restore_focus`

```python
def restore_focus(window: Window) -> None
```

Give `window` the focus back: on the widget that last had it in it, else its first that takes it. Not when the focus is in it already, when it is not the top window, when a dialog is over it, or while a menu is open (the keys belong to the menu; `DropMenuBar.deactivate` gives the focus back when it closes).
