# `turboframe.ui.inspector`

Source: [turboframe/ui/inspector.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/ui/inspector.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

The UI inspector: the running application's widgets, as a tree, and what each one is (#21).

It reads the widgets Textual already keeps; it adds no dependency, changes nothing in the application but a class on the widget it points at (a tint over it), and is opened only when the application, or the person running it, asks for it.

- `widget_tree(root)` is the tree as data: one `Node` per widget, depth first, with its depth, its label
  (`Type#id.class`) and whether it has the focus, is hidden or is the one under the mouse.
- `widget_details(widget)` is what the inspector shows about one widget: its type and module, id and
  classes, where it is on the screen, whether it can take the focus or has it, whether it is shown, its Turbo
  Vision state and options, a few of its styles, and its CSS path.
- `inspect_text(app)` is every screen of the app as an indented text, to log or copy (a bug report, a test
  that fails).
- `InspectorWindow` is the window: the tree of the screen in front (the window itself left out) above, the
  chosen widget's details below. The widget under the bar is tinted. F5 reads the tree again, Ctrl+F
  goes to the widget that had the focus, Ctrl+C copies `inspect_text`.
- `open_inspector(app)` puts the window on the desktop (or brings it to the front).

`DesktopApp` binds Ctrl+F12 to `open_inspector` when the environment has `TURBOFRAME_INSPECTOR=1`, so any application can be inspected without a change to it; an application may also give it a menu item.

## Contents

[`ENV`](#env), [`INSPECTED`](#inspected), [`InspectorWindow`](#class-inspectorwindow), [`Node`](#class-node), [`inspect_text`](#inspect_text), [`inspector_enabled`](#inspector_enabled), [`open_inspector`](#open_inspector), [`widget_details`](#widget_details), [`widget_label`](#widget_label), [`widget_tree`](#widget_tree)

### `ENV`

`'TURBOFRAME_INSPECTOR'`

### `INSPECTED`

`'-tf-inspected'`

### class `InspectorWindow`

```python
class InspectorWindow(TVWindow)
InspectorWindow(title: str = '', *, number: int = 0)
```

The screen's widgets above, the chosen one's details below.

- **`root() -> Widget`**
- **`reread() -> None`**: Read the tree again; the bar stays on the same widget when it is still there.
- **`select(index: int) -> None`**
- **`point_at(index: int) -> None`**: Show the details of the node `index` and tint its widget (an outline would cover what textual-vision draws).
- **`node_of(widget: Widget) -> int`**
- **`action_reread() -> None`**
- **`action_to_focus() -> None`**
- **`action_copy_tree() -> None`**

### class `Node`

```python
class Node
Node(widget: Widget, depth: int, label: str, focused: bool = False, hidden: bool = False, hovered: bool = False)
```

One widget of the tree.

- **`line() -> str`**: The node as a line of the inspector: indented, with `*` for the focus, `~` for the mouse and `(hidden)`.

### `inspect_text`

```python
def inspect_text(app, *, skip: tuple[Widget, ...] = ()) -> str
```

Every screen of the app, bottom first, as the inspector's lines.

### `inspector_enabled`

```python
def inspector_enabled(environ=None) -> bool
```

Whether the environment asks for the inspector (`TURBOFRAME_INSPECTOR=1`).

### `open_inspector`

```python
def open_inspector(app) -> InspectorWindow
```

The app's inspector window, put on the desktop the first time and brought to the front.

### `widget_details`

```python
def widget_details(widget: Widget) -> list[tuple[str, str]]
```

What the inspector says about `widget`, as (name, value) pairs.

### `widget_label`

```python
def widget_label(widget: Widget) -> str
```

`Type#id.class.class`: the widget as a CSS selector would name it (the inspector's own class left out).

### `widget_tree`

```python
def widget_tree(root: Widget, *, skip: tuple[Widget, ...] = ()) -> list[Node]
```

`root` and the widgets under it, depth first; the widgets in `skip` and what is under them are left out.
