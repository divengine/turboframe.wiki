# `turboframe.ui.tabs`

Source: [turboframe/ui/tabs.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/ui/tabs.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

Tabbed documents: several documents in one window, a strip of tabs above them, one shown at a time. The documents are held by Textual's `ContentSwitcher`; the strip is drawn in the window's own colours (the active tab in reverse), and scrolls to keep the active tab in sight when they do not fit.

```python
window = TabbedWindow("Documents")
app.insert_window(window)
await window.tabs.add(TextArea(text), "notes.txt")
window.tabs.activate("notes.txt")       # or a click on its tab, or Ctrl+PgDn and Ctrl+PgUp
```

## Contents

[`DocumentTabs`](#class-documenttabs), [`TabStrip`](#class-tabstrip), [`TabbedWindow`](#class-tabbedwindow)

### class `DocumentTabs`

```python
class DocumentTabs(Container)
DocumentTabs(*, id: str | None = None, classes: str | None = None)
```

Documents under a strip of tabs, one shown. `add` a widget under a title (and a `key`, by default the title), `activate`, `close`, `next` and `previous` (Ctrl+PgDn, Ctrl+PgUp); `Activated` is posted when another document comes up, `Closed` when one goes.

- **`keys() -> list[str]`**: The documents' keys, in tab order.
- **`widget(key: str) -> Widget`**
- **`title(key: str) -> str`**
- **`active`** (property): The key of the document shown, or None without documents.
- **`async add(widget: Widget, title: str, key: str | None = None, *, activate: bool = True) -> str`**: Add `widget` as a document under `title` (its tab) and `key` (by default the title), after the others; shown when `activate` or when it is the first. Returns the key.
- **`activate(key: str) -> None`**: Show document `key`, with the focus in it.
- **`set_title(key: str, title: str) -> None`**: Change the tab of document `key` (a file saved under another name, a mark for unsaved changes).
- **`async close(key: str) -> None`**: Take document `key` away; the one after it (or before, if it was the last) is shown.
- **`next(step: int = 1) -> None`**: Show the next document (`step` -1: the previous one), round.
- **`previous() -> None`**
- **`action_next() -> None`**
- **`action_previous() -> None`**

### class `TabStrip`

```python
class TabStrip(Widget)
TabStrip()
```

One row: a tab for each document, the active one in reverse; a click picks one.


### class `TabbedWindow`

```python
class TabbedWindow(TVWindow)
TabbedWindow(title: str = '', **kwargs)
```

A window holding tabbed documents (`tabs`, a `DocumentTabs`).
