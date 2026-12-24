# `turboframe.ui.textview`

Source: [turboframe/ui/textview.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/ui/textview.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

A text file of any size, read only, a screen at a time (#18).

`CodeEditor` (a `TextArea`) holds the whole text and its syntax tree: right for a source file, not for a log of gigabytes. This viewer never reads the file whole:

- `LineIndex`: where each line starts, found a megabyte at a time (`step`) by the view in the background,
  so the first lines show at once and the rest come while the user reads. Lines end in `\n` (a `\r`
  before it is dropped); the text is decoded line by line (UTF-8 by default; a byte that does not decode shows
  as U+FFFD).
- `TextFileView`: the lines, with their numbers. Up, Down, PgUp, PgDn, Ctrl+Home and Ctrl+End move the line
  bar; Left, Right, Home and End scroll sideways. Shift with Up, Down, PgUp or PgDn selects lines, and Ctrl+C
  copies them (or the line under the bar). Tabs are every 8 columns; a wide character (CJK, most emoji) takes
  two columns and a combining mark none, as the terminal draws them; a control character shows as `·`.
  `goto_line(n)` and `await find(pattern)` (a pattern of `turboframe.search`: the Find dialog's
  options) move the bar; the match found is highlighted.
- `TextFileWindow`: a window with the view, its title the file's name, and `await find_dialog()`,
  `await search_again()` and `await goto_dialog()` to call from a worker with the Find and Go to line
  dialogs every TurboFrame application has.

`TextFileView.Moved` (the line under the bar) and `TextFileView.Indexed` (lines found so far, and whether the whole file was read) let an application keep a status line.

## Contents

[`LineIndex`](#class-lineindex), [`TextFileView`](#class-textfileview), [`TextFileWindow`](#class-textfilewindow), [`cells`](#cells), [`shown`](#shown)

### class `LineIndex`

```python
class LineIndex
LineIndex(path: Path, *, encoding: str = 'utf-8')
```

The offsets where the lines of `path` start; `step()` reads the next megabyte.

- **`close() -> None`**
- **`step() -> bool`**: Index the next megabyte; True once the whole file is indexed.
- **`lines`** (property): Lines known: while indexing, the complete ones; then all (a last `\n` starts no line).
- **`line(number: int) -> str`**: Line `number` (from 0), without its end; '' past the lines known.

### class `TextFileView`

```python
class TextFileView(ScrollView)
TextFileView(index: LineIndex, *, line_numbers: bool = True, name: str | None = None, id: str | None = None, classes: str | None = None)
```

The lines of a `LineIndex`, read only, a screen at a time.

- **`async wait_indexed(line: int | None = None) -> None`**: Until the whole file is indexed, or line `line` is known.
- **`selection() -> tuple[int, int] | None`**: The selected lines as (first, after last), or None.
- **`goto_line(line: int, *, select: bool = False) -> None`**: Put the bar on line `line` (from 0; kept within the lines known), the selection grown with `select`.
- **`action_move(lines: int, select: bool = False) -> None`**
- **`action_page(pages: int, select: bool = False) -> None`**
- **`action_edge(end: bool) -> None`**
- **`action_side(columns: int) -> None`**
- **`action_line_edge(end: bool) -> None`**
- **`selected_text() -> str`**: The selected lines, or the line under the bar, joined by `\n`.
- **`action_copy() -> None`**
- **`async find(pattern: re.Pattern[str], *, backward: bool = False, start: int | None = None) -> bool`**: Find `pattern` from the line after the bar (before it, `backward`; or from line `start`); put the bar on the first line that has it and highlight the match. False when no line has it.

### class `TextFileWindow`

```python
class TextFileWindow(TVWindow)
TextFileWindow(path: Path, *, encoding: str = 'utf-8', line_numbers: bool = True, title: str = '', number: int = 0, **kwargs)
```

A window with a `TextFileView` of `path`.

- **`async find_dialog() -> bool`**: Ask for the text with the Find dialog, then find it (call from a worker). False: cancelled or not found (the user was told).
- **`async search_again() -> bool`**: Find the same text again, from the bar (call from a worker); the Find dialog when nothing was searched yet.
- **`async goto_dialog() -> bool`**: Ask for a line number and go there (call from a worker).

### `cells`

```python
def cells(line: str) -> int
```

The columns `line` takes on screen: tabs to the next stop and characters as wide as the terminal draws them (two for CJK, none for a combining mark).

### `shown`

```python
def shown(line: str) -> str
```

A line as the viewer draws it: control characters as `·` (a tab stays a tab).
