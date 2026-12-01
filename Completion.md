# Completion

`turboframe.ui.completion` has the two boxes an editor shows next to the cursor: the list of completions, and a box with a call's signature or an item's documentation. Both look like Turbo Vision menus, cast a shadow, and never take the focus: the editor keeps it and forwards the keys.

## The data

A provider, such as a language's own completion or a language server, looks at the text before the cursor and returns a `CompletionResult`:

```python
from turboframe.ui.completion import CARET, Completion, CompletionResult

def complete(text: str, cursor: int) -> CompletionResult | None:
    start = cursor
    while start and (text[start - 1].isalnum() or text[start - 1] == "_"):
        start -= 1
    prefix = text[start:cursor]
    names = ["print", "property", "pow"]
    return CompletionResult(start, prefix, [
        Completion(name, f"{name}({CARET})", detail="builtin")  # CARET: where the cursor goes
        for name in names if name.startswith(prefix)
    ])
```

Accepting an item replaces `text[start:cursor]` with its `insert`. `after` is inserted after the cursor unless it is already there, `extra` holds other edits (an import line), `retrigger` completes again at once, and `data` keeps where the item came from, to ask for its documentation later.

## The boxes

The editor owns the popups, shows them, and implements `accept_completion()`, which the list calls on a click:

```python
from turboframe.ui.completion import CompletionPopup, InfoPopup, signature_lines

class Editor(TextArea):
    def on_mount(self) -> None:
        self.popup = CompletionPopup(self)
        self.info = InfoPopup("signature")
        self.screen.mount(self.popup, self.info)
        self.popup.display = self.info.display = False

    def show_completion(self, result, explicit: bool) -> None:
        x, y = self.cursor_screen_offset
        self.popup.show(result, explicit=explicit, at=(x, y), screen_size=self.screen.size)

    def accept_completion(self) -> None:
        item = self.popup.selected
        ...  # insert item.insert, place the cursor at CARET
        self.popup.display = False
```

While the list is open, the editor forwards Up and Down to `popup.move(-1)` and `move(1)`, PgUp and PgDn to `page(-1)` and `page(1)`, Enter and Tab to `accept_completion()`, and Esc hides the list. Everything else is typed into the editor, and the editor shows the list again with the new result: if the start is the same, the selected item stays selected.

The list opens under the cursor, or above it near the bottom of the screen, and keeps room for its shadow. Past ten items its bottom border counts them (` 12/25 `).

`signature_lines(label, start, end, doc, width)` lays a signature out for `InfoPopup.show(lines, x=, y=, mark=)`: the parameter being typed (`label[start:end]`) is highlighted, a long label is cut around it, and the documentation is wrapped under it.

Colours come from the theme (`$surface`, `$text`, `$text-muted`, `$accent`); see [[Themes and Colors]].

API: [[`turboframe.ui.completion`|API-turboframe.ui.completion]].
