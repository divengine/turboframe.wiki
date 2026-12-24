# `turboframe.ui.dialogs`

Source: [turboframe/ui/dialogs.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/ui/dialogs.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

Turbo Vision dialogs over the desktop: message boxes, the file and folder dialog, Find and Replace, Go to line, a one-line input with Browse.

- `DialogScreen` runs one dialog modally: the desktop stays visible behind it (with Turbo Vision's
  shadows) and Esc cancels it. In a worker, `await app.push_screen_wait(DialogScreen(dialog))`
  returns the command the dialog ended with.
- `TVDialog` composes its controls inside the window content; Enter in an input line or a cluster presses
  the default button; what its input lines held joins their histories when it ends with anything but Cancel.
  An application's own dialogs subclass `TVDialog` and yield their controls from `compose_content()`.

## Contents

[`CM_BROWSE`](#cm_browse), [`CM_CHANGE_ALL`](#cm_change_all), [`CM_SHOW_HIDDEN`](#cm_show_hidden), [`CM_SORT_DATE`](#cm_sort_date), [`CM_SORT_EXTENSION`](#cm_sort_extension), [`CM_SORT_NAME`](#cm_sort_name), [`CM_SORT_SIZE`](#cm_sort_size), [`DialogScreen`](#class-dialogscreen), [`FileDialog`](#class-filedialog), [`FileList`](#class-filelist), [`GotoLineDialog`](#class-gotolinedialog), [`InputDialog`](#class-inputdialog), [`MessageBox`](#class-messagebox), [`PathBar`](#class-pathbar), [`SearchDialog`](#class-searchdialog), [`TVDialog`](#class-tvdialog), [`browse_into`](#browse_into), [`choose_folder`](#choose_folder), [`confirm`](#confirm), [`file_info`](#file_info), [`information`](#information), [`name_problem`](#name_problem), [`open_file`](#open_file), [`open_files`](#open_files), [`replace_prompt`](#replace_prompt), [`save_file`](#save_file), [`shown_path`](#shown_path)

### `CM_BROWSE`

`10257`

### `CM_CHANGE_ALL`

`10256`

### `CM_SHOW_HIDDEN`

`10315`

### `CM_SORT_DATE`

`10314`

### `CM_SORT_EXTENSION`

`10312`

### `CM_SORT_NAME`

`10311`

### `CM_SORT_SIZE`

`10313`

### class `DialogScreen`

```python
class DialogScreen(ModalScreen)
DialogScreen(dialog: Dialog)
```

Runs one Dialog modally over the desktop (no dimming, centred).

- **`action_cancel() -> None`**

### class `FileDialog`

```python
class FileDialog(TVDialog)
FileDialog(title: str, directory: Path, *, name: str = '', pattern: str = '*', ok_label: str | None = None, folders: bool = False, buttons: Sequence[tuple[str, Command, str]] = (), select_name: bool | None = None, filters: Sequence[tuple[str, str]] = (), save: bool = False, must_exist: bool = False, multiple: bool = False, show_hidden: bool = False, sort: str = 'name')
```

Open / Save-as dialog, laid out as Turbo Pascal's: the name line (with its history), the files on cyan with their scroll bar, the buttons in a column at the right, and the pane below with the folder and the file under the bar (size, date). One column of names: today's are longer than 8.3.

Entries are `..`, folders (`name/`) and files matching the wildcard (several separated by `;`). `chosen` holds the resulting path once the dialog ends with OK. With `folders` it lists only folders and OK on `.` chooses the one shown.

Typing in the list filters it; Backspace goes up a folder; a click on a part of the folder in the pane goes there. Alt+F10 (or a right click on the files) sorts them by name, extension, size or date and shows or hides the hidden ones (Ctrl+H too).

Options, all off by default:

- `filters`: (label, wildcard) pairs offered in a File type list
  (`[("Python files", "*.py;*.pyi"), ("All files", "*")]`);
- `save`: a Save dialog: the name is checked (`name_problem`) and an
  existing file is replaced only after a question;
- `must_exist`: the file must exist (an Open dialog);
- `multiple`: Ins marks files; OK gives the marked ones, whichever file
  the name line shows (a folder or a wildcard there still opens it);
  `chosen_all` holds them after OK (`chosen` the first);
- `show_hidden`, `sort`: how the list starts.

A folder that cannot be read is not entered: the dialog says why and stays.

- **`show_info(index: int | None = None) -> None`**: The pane: the folder and its wildcard, then the entry under the bar.
- **`say(text: str) -> None`**: A problem, on the pane's second line (and as a notification).
- **`go_to(folder: Path) -> bool`**: Show `folder`; False (and why, on the pane) when it cannot be read.
- **`go_up() -> None`**
- **`entry_focused(index: int) -> None`**
- **`entry_chosen(index: int) -> None`**
- **`is_marked(index: int) -> bool`**
- **`toggle_mark(index: int) -> None`**: Mark a file, or unmark it (folders and `..` are never marked).
- **`toggle_hidden() -> None`**
- **`sort_by(sort: str) -> None`**
- **`options_menu()`**
- **`local_menu(at: tuple[int, int] | None = None) -> None`**
- **`accept(text: str) -> None`**

### class `FileList`

```python
class FileList(WheelList, FilteredList, ListBox)
FileList(dialog: 'FileDialog', **kwargs)
```

The files of the folder, on Turbo Pascal's cyan: the chosen one white on green while the list has the focus, yellow when the focus is elsewhere. Reports the chosen entry and accepts on a double click. Ins marks a file when the dialog takes several; Backspace (with no filter typed) goes up a folder; a right click opens the dialog's local menu.

- **`focus_item(item: int) -> None`**
- **`select_item(item: int) -> None`**
- **`tv_handle_key(event: events.Key) -> bool`**

### class `GotoLineDialog`

```python
class GotoLineDialog(TVDialog)
GotoLineDialog(line: int)
```

- **`valid(command: Command) -> bool`**

### class `InputDialog`

```python
class InputDialog(TVDialog)
InputDialog(title: str, label: str, text: str = '', *, hint: str = '', select: tuple[int, int] | None = None, browse: tuple[str, Path] | None = None, browse_folders: bool = False, allow_empty: bool = False, history: str | None = None)
```

One line of text (a name or a path): `value` holds it after OK.

With `browse=(pattern, folder)` a Browse button picks a file with the file dialog and writes its absolute path (relative paths stay welcome); with `browse_folders`, a folder.

- **`title_text() -> str`**
- **`valid(command: Command) -> bool`**

### class `MessageBox`

```python
class MessageBox(TVDialog)
MessageBox(title: str, text: str, buttons: list[tuple[str, Command, str]], *, width: int = 52, default: int = 0)
```

Text plus a row of buttons. Plain letters also press the buttons.

`default` is the button that Enter presses and that has the focus at first (the first one unless told otherwise: a question about running code starts on its safe answer).


### class `PathBar`

```python
class PathBar(Widget)
PathBar(**kwargs)
```

The folder as breadcrumbs: `~/work/turboframe/*.py`; a click on a part goes to that folder.

- **`show(folder: Path, tail: str, width: int) -> str`**: Show `folder` (and `tail`, a wildcard) in `width` cells; long paths lose their start.
- **`folder_at(x: int) -> Path | None`**

### class `SearchDialog`

```python
class SearchDialog(TVDialog)
SearchDialog(*, replace: bool, query: str, replacement: str, options: SearchOptions)
```

Find (`replace=False`) or Replace dialog, laid out like Turbo Pascal's.

After OK / Change all: `search_text`, `replacement` and `options` hold the input.


### class `TVDialog`

```python
class TVDialog(Dialog)
```

Dialog whose children are composed inside the window content.

- **`end_modal(command: Command) -> None`**

### `browse_into`

```python
async def browse_into(dialog: TVDialog, line: InputLine, title: str, pattern: str, start: Path, *, folders: bool = False) -> bool
```

File dialog over `dialog`; the chosen file's absolute path goes into `line`.

Call from a worker. `start`: the folder to begin in, unless `line` already names a file or folder that exists (relative paths are taken from `start`). `folders`: choose a folder, not a file.

### `choose_folder`

```python
async def choose_folder(app, title: str, directory: Path) -> Path | None
```

A folder: the one shown when OK is pressed on `.`, or None. Call from a worker.

### `confirm`

```python
def confirm(title: str, text: str) -> MessageBox
```

### `file_info`

```python
def file_info(path: Path, name: str, width: int) -> str
```

Turbo Pascal's second line: `NAME   size   May 4, 2019  10:16pm`; a link says so instead of its size.

### `information`

```python
def information(title: str, text: str) -> MessageBox
```

### `name_problem`

```python
def name_problem(name: str, *, windows: bool | None = None) -> str | None
```

What makes `name` (one file or folder name, not a path) unusable, or None. `windows`: check Windows' rules too (by default, on Windows only): no `< > : " | ? *` nor control characters, no dot or space at the end, no device name (CON, NUL, COM1...).

### `open_file`

```python
async def open_file(app, title: str, directory: Path, *, filters: Sequence[tuple[str, str]] = (), show_hidden: bool = False) -> Path | None
```

An Open dialog for one file that exists: its path, or None. Call from a worker.

### `open_files`

```python
async def open_files(app, title: str, directory: Path, *, filters: Sequence[tuple[str, str]] = (), multiple: bool = True, show_hidden: bool = False) -> list[Path] | None
```

An Open dialog: the files chosen (Ins marks several), or None when cancelled. Call from a worker.

### `replace_prompt`

```python
def replace_prompt() -> MessageBox
```

### `save_file`

```python
async def save_file(app, title: str, directory: Path, name: str = '', *, filters: Sequence[tuple[str, str]] = ()) -> Path | None
```

A Save dialog: the path to write (a name checked, an existing file replaced only after a question), or None. Call from a worker.

### `shown_path`

```python
def shown_path(path: Path) -> str
```

`path` with the home folder as `~`, as a shell shows it (a hosted workspace's: its virtual path).
