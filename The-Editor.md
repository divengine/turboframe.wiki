# The Editor

`turboframe.ui.editor` is a code editor in a Turbo Vision window: Textual's `TextArea` in the palette's colours, with what a desktop for code needs around it.

```python
from pathlib import Path
from turboframe.files import read_source
from turboframe.ui.editor import CodeEditor, EditorWindow

class PythonEditor(CodeEditor):
    SMART_LANGUAGES = frozenset({"python"})    # a language server knows it: completion, hovers, Ctrl+click
    BREAKPOINT_LANGUAGES = frozenset({"python"})
    INDENT_AFTER = (":",)                       # Enter indents one level more after these

class Editor(EditorWindow):
    EDITOR = PythonEditor

window = Editor(read_source(Path("app.py")), root=Path("."), number=app.free_number())
app.insert_window(window)
```

## The editor

`CodeEditor` gives you:

- the current palette's colours, which follow Options > Colors (see [[Themes and Colors]]); the syntax colours come from Textual's tree-sitter grammars when `textual[syntax]` is installed;
- Borland's block selection, drawn in the selection's colours over the syntax;
- Enter that keeps the line's indentation, and Esc that stays in the editor;
- `go_to(row, column, length)`, which selects and shows the place with its line in the middle and keeps a line that fits from its start;
- over the text: a language server's diagnostics (`set_diagnostics`) and your own marks (`set_marks([(start, end, "diff.add")])`: a blamed line, a step of a trace);
- in the gutter: git's changed lines (`set_change_marks({row: "add" | "mod" | "del"})`) and a debugger's breakpoints and current line (`set_debug_marks(rows, current)`), with glyphs on monochrome themes.

What you say about languages are class attributes: `LANGUAGES` (a suffix to Textual's language), `SMART_LANGUAGES`, `NAVIGABLE` (Ctrl+click goes to a definition there too), `BREAKPOINT_LANGUAGES` and `INDENT_AFTER`. `register_languages()` registers grammars Textual does not have.

## Completion, signatures, hovers

The editor hosts the completion list, a call's signature, a completion's documentation and a hover (see [[Completion]]), and asks your application for them, through methods it looks for on it:

| Your application's method | When |
|---|---|
| `lsp_complete(editor, explicit)` | typing, or Ctrl+Space / Ctrl+N: answer with `editor.show_completion(result, explicit)` |
| `lsp_document(editor, item)` | a completion is selected: `editor.show_doc(lines)` |
| `lsp_signature_changed(editor)` | the cursor moved in a call: `editor.show_signature(lines, mark)` |
| `lsp_go_to_definition(editor)` | Ctrl+click (or your F12) |
| `toggle_breakpoint_at(editor, row)` | a click on a line number |

[[LSP Helpers]] has the language server's session that answers them. Without these methods the editor is a plain one, and Ctrl+Space says that there is no completion in this file.

## The window

`EditorWindow` owns one file: the text it was read with (`saved_text`) and the file's stamp on disk (see [[Files]]). It is `dirty` while the editor's text differs, and its bottom border shows `* 12:5`. `saved(source)` and `moved(path)` keep it in step with the disk; a window without a file is untitled (`NONAME01`). Your application hears `editor_changed(window)` and `cursor_moved(window)`, and the close icon asks it `request_close(window)`, so it can ask about unsaved changes.

`OutputWindow` shows text to read, in Turbo Pascal's Output colours: `window.show("Output: run", text)`.

API: [[`turboframe.ui.editor`|API-turboframe.ui.editor]].

## The application's editing flows

Three mixins give your `DesktopApp` what a code editor's menus do. Each has an async dispatcher for your `run_command` (`editor_command`, `search_command`, `lsp_command`); the keys and menus stay yours.

```python
from turboframe.ui.editing import EditorMixin
from turboframe.ui.lsp import LspMixin
from turboframe.ui.searching import SearchMixin

class Workbench(LspMixin, SearchMixin, EditorMixin, ExplorerMixin, DesktopApp):
    EDITOR_WINDOW = Editor                       # your EditorWindow
    LSP_SERVERS = (PYRIGHT,)                     # ServerSpecs (see [[LSP Helpers]])

    async def run_command(self, command, info=None):
        for handler in (self.editor_command, self.search_command, self.lsp_command):
            if await handler(command, info):
                return
```

- **`EditorMixin`**: New (untitled `NONAME` windows, saved through Save as), Open, Save (atomic; asks before overwriting a file another program changed), Save as (asks before replacing; refuses a file open in another window), Save all, Close (asks about unsaved changes), `close_all()` before exiting, Go to line, `goto_location(path, start, end)`. Extend `after_open`, `after_save`, `after_close`, `editor_changed` and `cursor_moved` with `super()`.
- **`SearchMixin`**: Find, Replace (with its prompt and Change all) and Search again over the active editor, wrapping around, sharing the last text with find in files (see [[Search]]).
- **`LspMixin`**: the language server in the editor (needs the `lsp` extra). It starts the server a file needs (`lsp_server_for`), keeps it informed, answers the editor's completion, signature, documentation and Ctrl+click, fills its diagnostics, and gives Go to definition, References, Hover, Go back, a Problems window and Restart. Your language's details are hooks: `lsp_trigger`, `lsp_in_call`, `lsp_quiet_here`, `lsp_clean`, `lsp_normalize`, `lsp_diagnostics_filter`. Before exiting: `if await self.close_all(): await self.lsp_shutdown()`.

API: [[`turboframe.ui.editing`|API-turboframe.ui.editing]], [[`turboframe.ui.searching`|API-turboframe.ui.searching]], [[`turboframe.ui.lsp`|API-turboframe.ui.lsp]].
