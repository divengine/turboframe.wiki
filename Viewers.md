# Viewers

A text file of any size read a screen at a time, a file's bytes in hexadecimal, and copies that reach the system's clipboard. Code read only and Markdown were already there: `CodeEditor(read_only=True)` and Textual's `MarkdownViewer`.

| | |
|---|---|
| Use it for | logs and dumps too large for an editor; binary files to inspect or patch; copying from the application to other programs |
| Import | `from turboframe.ui.textview import TextFileWindow`, `from turboframe.ui.hexview import HexWindow`, `from turboframe.ui.clipboard import ClipboardMixin` |
| Needs | nothing beyond TurboFrame (on `main`, after v0.6.1) |
| Example | [examples/viewers/viewers_desk.py](https://github.com/divengine/turboframe/blob/main/examples/viewers/viewers_desk.py) (a log of 200,000 lines, bytes, code, Markdown); the catalog has "Bytes in hexadecimal" |

![A binary file with two bytes changed in Editing mode, beside a log of 200,000 lines with "café" found](images/viewers.png)

## A text file of any size

```python
window = TextFileWindow(Path("server.log"))
app.insert_window(window)
```

The window opens at once. Where each line starts is found a megabyte at a time while the user reads (`TextFileView.Indexed` says how many lines so far); a line is read and decoded when it is drawn. Nothing holds the whole file.

- Up, Down, PgUp, PgDn, Ctrl+Home and Ctrl+End move the line bar; Left, Right, Home and End scroll sideways.
- Shift with Up, Down, PgUp or PgDn selects lines; Ctrl+C copies them, or the line under the bar.
- Columns are counted as the terminal draws them: a tab goes to the next stop of 8, a Chinese or Japanese character takes two columns, a combining accent none. A control character shows as `·`.
- From a worker: `await window.find_dialog()`, `await window.search_again()` and `await window.goto_dialog()` use the Find and Go to line dialogs (the same options as the editor's [[Search]]). `await view.find(pattern)` goes through the whole file, waiting for lines still being counted, and highlights the match.
- Lines end in `\n` (a `\r` before it is dropped). The text is UTF-8 unless `encoding=` says otherwise; a byte that does not decode shows as U+FFFD.

## Bytes

```python
window = HexWindow(Path("firmware.bin"))
app.insert_window(window)
...
window.document.save()        # FileProblem, or ChangedOnDisk when another program changed it
window.view.refresh_document()
```

Each row is the offset, 16 bytes in hexadecimal (8 in a narrow window) and the same bytes as text; a byte that is not printable ASCII shows as `.`. The file is read a page at a time, so a file of gigabytes opens at once.

- **It only views** until `view.editing` is on (Ctrl+E). Then a hexadecimal digit changes half a byte and, in the text column (Tab), a printable character the whole byte. Ctrl+Z and Ctrl+Y undo and redo. Changed bytes show in another colour, and the window's title gets `*`.
- **Changes only overwrite bytes**: nothing is inserted or deleted, so the size and every offset stay where they were.
- **The save is atomic**: a new file is written beside the old one, byte for byte with the changes, and replaces it. A failed save leaves the file as it was. A file changed on disk since it was opened is refused unless `save(overwrite=True)`.
- Shift with the arrows selects; Ctrl+C copies the bytes as hexadecimal from the hexadecimal column, as text from the other.
- `HexView.Moved` (the cursor's offset) and `HexView.Changed` let the application keep a status line.

## The system's clipboard

Textual's copy asks the terminal to put the text on the clipboard (OSC 52); many terminals ignore it, and Textual's paste only knows what Textual itself copied. With `ClipboardMixin` first in its bases, an application's copies also go to the computer's clipboard, and a `TextArea`'s paste reads it:

```python
class MyApp(ClipboardMixin, DesktopApp):
    ...
```

It uses what the system has, with no new dependency: the clipboard API on Windows, `pbcopy` and `pbpaste` on macOS, `wl-copy` and `wl-paste` under Wayland, `xclip` or `xsel` under X. Without any of them it does what Textual does. In the [[Web Mode]] and the [[Hosted Web Mode]] it never touches the clipboard of the computer serving the application. `system_copy(text)` and `system_paste()` are there for an application's own use.

## Not here

A character map, deferred until an application asks for one. Editing text files of any size: the viewer reads only, an editor holds its text.

## Reference

[`turboframe.ui.textview`](API-turboframe.ui.textview), [`turboframe.ui.hexview`](API-turboframe.ui.hexview), [`turboframe.ui.clipboard`](API-turboframe.ui.clipboard)
