# Windows and Lists

![Four windows, tiled](images/windows.png)

## TVWindow

`TVWindow(title, number=0)` (`turboframe.ui.windows`) is a textual-vision `Window` with Turbo Vision's chrome:

- a frame with the title, the number at the right, and the close and zoom boxes; double when active, single when not;
- scroll bars **on the border**, bound to its largest scrolling widget, as Turbo Pascal's editor windows had them;
- its content from `compose_content()`.

```python
class LogWindow(TVWindow):
    def __init__(self, number: int) -> None:
        super().__init__("Log", number=number)
        self.log = TextArea(read_only=True)

    def compose_content(self) -> ComposeResult:
        yield self.log
```

`window.zoom()` toggles full size, as the zoom box and F5 do in Turbo Vision. `window.frame` and `window.content` are its frame and content container, or None while it opens or closes. Work that ends later checks `window.closing` before it paints.

## Lists and trees you filter by typing

Typing in a filtered list narrows it to the items that contain what you typed, case aside. The filter shows on the list's top line, with the count. Backspace edits it, and Esc clears it before it does anything else.

- `Filtered(widget)` puts the filter line above a list or tree.
- `FilteredList` and `FilteredTree` are the mixins that make a list or tree filterable. `MessageList`, the history popups and the file dialog's list use them.
- `matches(text, query)` is the test.

```python
from turboframe.ui.filter import Filtered
from turboframe.ui.windows import MessageList

class Names(TVWindow):
    def compose_content(self) -> ComposeResult:
        self.list = MessageList(["alpha", "beta", "gamma"])
        yield Filtered(self.list)
```

![A filtered list](images/windows.gif)

## The locations window

`LocationsWindow(title, number)` is a filtered list of `MessageItem(text, path=None, start=None, end=None)`: lines, each optionally a place in a file. `show(items)` fills it. Enter, or a double click, on an item with a place calls your application's `goto_location(path, start, end)`. Use it for search results, compiler messages, a git log.

```python
window = LocationsWindow("Find results", number=app.free_number())
app.insert_window(window)
window.show([MessageItem("shop.py:12 total = 0", Path("shop.py"), 240, 249)])
```

## Smaller pieces

- `WheelList`: a textual-vision `ListBox` that scrolls with the mouse wheel.
- `PassiveScrollBar` and `FrameScrollBar`: Turbo Vision's scroll bars, drawn by you or on a window's border.
- `RuleFrame`, `IndicatorFrame`: the frames. `Rule`, `VRule`, `HRule`: single lines in the frame's colour.

API: [[`turboframe.ui.windows`|API-turboframe.ui.windows]], [[`turboframe.ui.filter`|API-turboframe.ui.filter]].
