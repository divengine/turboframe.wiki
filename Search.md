# Search

`turboframe.search` finds and replaces in plain text, with the options of Turbo Pascal's Find dialog. It knows nothing about widgets: use it on an editor's text, a file, a list.

```python
from turboframe.search import SearchError, SearchOptions, compile_pattern, find_wrapping, replace_all

options = SearchOptions(case_sensitive=False, whole_words=True, regex=False)
try:
    pattern = compile_pattern("total", options)
except SearchError as error:
    print(error)            # "Empty search text", "Bad regular expression: ..."
else:
    match, wrapped = find_wrapping(text, pattern, cursor)   # from the cursor, then from the top
    new_text, count = replace_all(text, pattern, "sum", options)
```

| | |
|---|---|
| `SearchOptions(case_sensitive=False, whole_words=False, regex=False, backward=False, entire_scope=False, prompt=True)` | what `SearchDialog` collects |
| `compile_pattern(text, options)` | a `re.Pattern`; `SearchError` with a message to show |
| `find(text, pattern, pos, backward=False)` | the next match from `pos`, or the previous one |
| `find_wrapping(text, pattern, pos, backward=False)` | the same, then from the other end: `(match, wrapped)` |
| `expand(match, replacement, options)` | the replacement for one match (`\1` only with `regex`) |
| `replace_all(text, pattern, replacement, options, start=0)` | `(new text, count)` |

Empty matches are skipped, so `a*` never loops. In literal mode, metacharacters in the text are not special and `\1` in the replacement is just text.

`SearchDialog` (see [[Dialogs]]) collects these options, and step 3 of the tutorial ([[Tutorial Dialogs]]) wires both to an editor.

API: [[`turboframe.search`|API-turboframe.search]].

## Find in files

`turboframe.ui.findfiles` looks for a text in every file of a folder, the way Borland Pascal's Tools > Grep did, and lists what it finds in a window: a row per line with a match, `parts/header.tpl(12): <the line>`. Enter or a double click goes there.

Mix `FindInFilesMixin` into your `DesktopApp`, give it a `folder`, and run `find_in_files()` from a worker:

```python
from textual import work
from turboframe.ui.app import DesktopApp
from turboframe.ui.findfiles import FindInFilesDialog, FindInFilesMixin

FindInFilesDialog.MASK_HINT = "*.py;*.toml"        # the example in the dialog's Files label

class Workbench(FindInFilesMixin, DesktopApp):
    def __init__(self, folder):
        super().__init__()
        self.folder = folder

    @work
    async def find(self) -> None:                   # Search > Find in files (Shift+F2)
        await self.find_in_files()

    def goto_location(self, path, start, end=None):  # a result was chosen: open path, select start:end
        ...
```

The dialog asks for the text, the files (masks like `*.py;*.md`; `*` is every file) and the Find dialog's options. The files are `project_files(folder)` (see [[Files]]): git's list in a repository, else a walk that skips caches and virtual environments. An open editor's text is searched as it is being edited, saved or not.

The search runs in a thread, so the desktop stays responsive. It stops at `MAX_FILES` files, `MAX_MATCHES` matches or `MAX_SECONDS` seconds, skips files that are not text, and tells the user when a bound stopped it.

The mixin's hooks have defaults; override the ones your application does differently:

| Hook | Default |
|---|---|
| `find_files_root()` | the application's `folder` |
| `find_files_edited()` | every window with a `path` and an `editor` holding `text` (an untitled editor, whose path is None, is skipped) |
| `find_files_selection()` | the active window's selection, when it is on one line |
| `find_files_no_root()` | a message box: "Open a folder first." |
| `show_find_results(window)` | `insert_window(window)`; place it along the bottom, for example |

The last text and options stay in `search_text` and `search_options`, which your Search > Find can share. The pieces work on their own too: `search(root, files, pattern)` returns the `Hit`s and `result_items(...)` the window's rows.

API: [[`turboframe.ui.findfiles`|API-turboframe.ui.findfiles]].
