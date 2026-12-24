# `turboframe.ui.hexview`

Source: [turboframe/ui/hexview.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/ui/hexview.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

A file's bytes in hexadecimal and as text, viewed and, when asked for, changed in place (#18).

Textual has nothing for binary files; this is TurboFrame's own, small and in three parts:

- `HexDocument`: the bytes of a file (or of a `bytes` value), read a page at a time as they are shown, so a
  file of gigabytes opens at once. Changes are kept apart from the file (`changes`) until `save`: they only
  overwrite bytes, never insert or delete, so the file keeps its size and every offset stays where it was.
  `undo` and `redo` walk them back and forth. `save` writes a new file beside the old one, byte for byte
  with the changes, and replaces it (as `turboframe.files.write_source` does): a failed save leaves the file as
  it was; a file changed on disk by another program since it was opened is refused (`ChangedOnDisk`) unless
  `overwrite` is given.
- `HexView`: the widget. Each row is the offset, the bytes in hexadecimal and the same bytes as text (ASCII;
  a byte that is not a printable ASCII character shows as `.`). 16 bytes a row when they fit, 8 otherwise.
  The arrows, PgUp/PgDn, Home/End (the row), Ctrl+Home/Ctrl+End move; with Shift they select; Tab goes from
  the hexadecimal column to the text one and back. It only views: Ctrl+E (`editing`) lets it change bytes,
  and the application can show that state. While editing, a hexadecimal digit changes the half byte under the
  cursor, and a printable ASCII character the byte in the text column; Ctrl+Z and Ctrl+Y undo and redo;
  changed bytes are shown in another colour. Ctrl+C copies the selection (or the byte under the cursor): as
  hexadecimal from the hexadecimal column, as text from the other.
- `HexWindow`: a window with a `HexView` of a file, its title marked while it has unsaved changes.

From an application:

```python
window = HexWindow(Path("firmware.bin"))
app.insert_window(window)
window.view.goto(0x1F0)
...
window.document.save()              # FileProblem / ChangedOnDisk to report
```

`HexView.Moved` (the cursor's offset) and `HexView.Changed` (the document's changes) let an application keep a status line.

## Contents

[`HexDocument`](#class-hexdocument), [`HexView`](#class-hexview), [`HexWindow`](#class-hexwindow), [`printable`](#printable)

### class `HexDocument`

```python
class HexDocument
HexDocument(path: Path | None = None, data: bytes | None = None)
```

The bytes of `path` (or `data`, kept in memory), with changes that overwrite bytes until saved.

- **`close() -> None`**: Let go of the file (the changes not saved are kept, and lost with the document).
- **`original(offset: int, length: int) -> bytes`**: The bytes as the file has them, without the changes.
- **`read(offset: int, length: int) -> bytes`**: The bytes from `offset` (at most `length`, fewer at the end), with the changes.
- **`byte(offset: int) -> int`**
- **`set_byte(offset: int, value: int) -> bool`**: Overwrite the byte at `offset`; False when it already has that value (nothing to undo).
- **`undo() -> int | None`**: Undo the last change; the offset it was at, or None when there is nothing to undo.
- **`redo() -> int | None`**
- **`revert() -> None`**: Drop every change (and what undo and redo had).
- **`save(*, overwrite: bool = False) -> None`**: Write the changes to the file, atomically. `ChangedOnDisk` when another program changed it since it was opened (unless `overwrite`); `FileProblem` when it cannot be written (the file is then as it was). The changes become the file's bytes: undo no longer goes back past them.

### class `HexView`

```python
class HexView(ScrollView)
HexView(document: HexDocument, *, name: str | None = None, id: str | None = None, classes: str | None = None)
```

A `HexDocument` as rows of offset, hexadecimal and text; changes only while `editing`.

- **`row_width(columns: int) -> int`**: Offset, two spaces, `columns` bytes as `xx ` with one more space after each 8, a space, the text.
- **`refresh_document() -> None`**: Draw again after the document changed outside the view (a save, a revert).
- **`selection() -> tuple[int, int] | None`**: The selected bytes as (first, after last), or None.
- **`goto(offset: int, *, select: bool = False) -> None`**: Put the cursor on byte `offset` (kept within the document), the selection grown with `select`.
- **`action_move(rows: int, columns: int, select: bool = False) -> None`**
- **`action_page(pages: int, select: bool = False) -> None`**
- **`action_row_edge(end: bool, select: bool = False) -> None`**
- **`action_edge(end: bool) -> None`**
- **`action_switch_column() -> None`**
- **`action_toggle_editing() -> None`**
- **`action_undo() -> None`**
- **`action_redo() -> None`**
- **`selected_bytes() -> bytes`**: The selection's bytes, or the byte under the cursor.
- **`action_copy() -> None`**

### class `HexWindow`

```python
class HexWindow(TVWindow)
HexWindow(path: Path | None = None, *, data: bytes | None = None, document: HexDocument | None = None, title: str = '', number: int = 0, **kwargs)
```

A window with a `HexView` of `path` (or of `data`, or of a `document` already open); its title gets `*` while there are changes.


### `printable`

```python
def printable(byte: int) -> str
```

How a byte shows in the text column: itself when it is printable ASCII, else `.`.
