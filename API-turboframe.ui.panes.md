# `turboframe.ui.panes`

Source: [turboframe/ui/panes.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/ui/panes.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

Split panes: two widgets side by side (or one above the other) in a window, a divider between them that the mouse drags. `Split` is a Textual container: it goes in a window's `compose_content`, and a `Split` may hold another one.

```python
def compose_content(self):
    yield Split(Outline(), TextArea(), size=24)                          # side by side, the first 24 wide
    yield Split(TextArea(), Log(), vertical=True, ratio=0.7)            # one above the other, 70 % on top
```

## Contents

[`Divider`](#class-divider), [`Split`](#class-split)

### class `Divider`

```python
class Divider(Widget)
Divider(vertical: bool)
```

The line between the panes, drawn in the window's text colour; the mouse drags it.


### class `Split`

```python
class Split(Container)
Split(first: Widget, second: Widget, *, vertical: bool = False, ratio: float = 0.5, size: int | None = None, minimum: int = 3, id: str | None = None, classes: str | None = None)
```

`first` and `second` side by side (`vertical`: one above the other), a divider between them.

The first pane is `size` cells wide (rows tall when vertical) when given, else `ratio` of the room; neither pane gets fewer than `minimum` cells while there is room. Dragging the divider, `set_size` and `move_divider` change it and post `Split.Moved`; a larger or smaller window keeps the first pane's share (its `ratio`).

- **`room`** (property): The cells the two panes share (the split's width, or height when vertical, less the divider).
- **`first_size`** (property): The first pane's size in cells, as laid out now.
- **`set_size(cells: int) -> None`**: Make the first pane `cells` wide (tall when vertical), within the room and `minimum`.
- **`move_divider(cells: int) -> None`**: Move the divider `cells` to the right (down when vertical; negative: the other way): Borland's keyboard way, for a command (Ctrl+arrows would take the editors' own keys).
- **`drag_to(screen_offset: int) -> None`**: The divider dragged to column `screen_offset` (row when vertical) of the screen.
