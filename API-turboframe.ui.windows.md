# `turboframe.ui.windows`

Source: [turboframe/ui/windows.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/ui/windows.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

Turbo Vision windows: the frame with the window number and the `* 12:5` indicator, the scroll bars drawn on the border of the active window, inner rules, and a list of places in files (Find in files).

## Contents

[`RuleFrame`](#class-ruleframe), [`IndicatorFrame`](#class-indicatorframe), [`Rule`](#class-rule), [`VRule`](#class-vrule), [`HRule`](#class-hrule), [`WheelList`](#class-wheellist), [`PassiveScrollBar`](#class-passivescrollbar), [`FrameScrollBar`](#class-framescrollbar), [`HBAR_AFTER_INDICATOR`](#hbar_after_indicator), [`TVWindow`](#class-tvwindow), [`palette_css`](#palette_css), [`MessageItem`](#class-messageitem), [`MessageList`](#class-messagelist), [`LocationsWindow`](#class-locationswindow)

### class `RuleFrame`

```python
class RuleFrame(Frame)
```

A frame that joins the inner rules of its window (VRule / HRule) in Ts.


### class `IndicatorFrame`

```python
class IndicatorFrame(RuleFrame)
IndicatorFrame(*args, number: int = 0, **kwargs)
```

Frame with the window number on the top border and a Borland-style `* 12:5` indicator (modified flag, line:column) on the bottom border.

- **`set_indicator(text: str) -> None`**

### class `Rule`

```python
class Rule(Widget)
```

An inner dividing line of a window, drawn like its frame (single line).

Where a rule meets the frame, the frame draws the T (see IndicatorFrame); where an HRule meets a VRule, the VRule draws it.


### class `VRule`

```python
class VRule(Rule)
```


### class `HRule`

```python
class HRule(Rule)
```


### class `WheelList`

```python
class WheelList
```

The mouse wheel on a Turbo Vision list (a ListViewer, which draws its own rows and is not one of Textual's scrolling views): a notch moves the bar three rows, as the list's scroll bar moves it.


### class `PassiveScrollBar`

```python
class PassiveScrollBar(ScrollBar)
PassiveScrollBar(horizontal: bool = False, **kwargs)
```

textual-vision's TScrollBar (▲ ▒ ■ ▼, ◄ ►) that never takes the focus: a click on it scrolls its view and leaves the focus where it was.

- **`tv_select_self() -> None`**

### class `FrameScrollBar`

```python
class FrameScrollBar(PassiveScrollBar)
FrameScrollBar(horizontal: bool = False)
```

Turbo Vision's standard scroll bar: drawn over the window's border.

As `TWindow::standardScrollBar` does, the vertical bar takes the right border and the horizontal one the bottom border (after the indicator, up to the resize corner), so the text keeps the column and the row a bar inside the window would take. Only the active window shows them, and only on an axis there is something to scroll. The bar is textual-vision's port of TScrollBar (▲ ▒ ■ ▼, ◄ ►): arrows a line, the track a page, the ■ dragged.

- **`get_component_rich_style(*names: str, partial: bool = False) -> Style`**
- **`sync(max_val: int, page: int, value: int) -> None`**: The view's state, without scrolling it back.
- **`set_params(min_val: int, max_val: int, page_step: int = 1, arrow_step: int = 1) -> None`**
- **`update_display() -> None`**
- **`scroll_to_value(value: int) -> None`**

### `HBAR_AFTER_INDICATOR`

`18`

### class `TVWindow`

```python
class TVWindow(Window)
TVWindow(title: str = '', *, number: int = 0, palette: str | None = None, **kwargs)
```

Window whose frame is an IndicatorFrame and whose content is composed.

Its scrolling view (the largest one) gets the standard scroll bars on the border where the view reaches it; the view's own bars go away there.

- **`palette`** (property): The window's palette, one of `themes.WINDOW_PALETTES`: blue (the default, the theme's window as it always was), cyan, gray, red, magenta or green. Set it to change the window's colours at any time; every theme has all six. Only this window changes: its siblings and dialogs keep theirs.
- **`closing`** (property): Being taken off (Textual marks it and all it holds before its children go) or gone: work that ends then (a check with Div, a theme change) has nothing left to paint.
- **`scroll_view() -> Widget | None`**: The view the border's bars scroll: the largest scrolling one.
- **`update_scroll_bars() -> None`**: Bind, place and show the bars (after a layout change, or the window's activation).
- **`sync_scroll_bars() -> None`**

### `palette_css`

```python
def palette_css(palette: str) -> str
```

The CSS of window palette `palette` (not blue, which is the chrome's own window and is not restyled), which `DesktopApp` carries for the five others (it needs TurboFrame's themes, which give the variables): the window's background and text, its frame (active, passive, title, icons) and the lists in it, from the theme's `$tf-window-<palette>-<role>` variables. A list with colours of its own (the debugger's, the locations') states them with `!important` to keep them in a palette window.

### class `MessageItem`

```python
class MessageItem
MessageItem(text: str, path: Path | None = None, start: int | None = None, end: int | None = None)
```

One line of the Messages window; with a location it jumps to the editor.


### class `MessageList`

```python
class MessageList(WheelList, FilteredList, ListBox)
```

- **`select_item(item: int) -> None`**

### class `LocationsWindow`

```python
class LocationsWindow(TVWindow)
LocationsWindow(title: str, number: int = 0)
```

A list of lines, each one maybe a place in a file: Enter (or a double click) on a located line jumps to it in the editor.

- **`show(items: list[MessageItem]) -> None`**
- **`activate(index: int) -> None`**
