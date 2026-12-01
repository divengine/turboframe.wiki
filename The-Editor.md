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
