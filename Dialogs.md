# Dialogs

`turboframe.ui.dialogs` has Turbo Vision's dialogs, laid out as Turbo Pascal's, with shadows over the desktop.

| | |
|---|---|
| ![MessageBox](images/message-box.png) | ![FileDialog](images/file-dialog.png) |
| ![SearchDialog](images/find-dialog.png) | ![ColorsDialog](images/colors-dialog.png) |

## Running one

From a worker, `await app.run_dialog(dialog)` returns the command the dialog ended with (see [[The Desktop]]). Without `DesktopApp`: `await app.push_screen_wait(DialogScreen(dialog))`. Esc is Cancel. Enter in an input line or a cluster presses the default button.

## The dialogs

| Dialog | Returns | Afterwards |
|---|---|---|
| `MessageBox(title, text, buttons, width=52, default=0)` | the button's command | |
| `confirm(title, text)` | `Command.YES`, `Command.NO`, or Cancel (Esc) | |
| `information(title, text)` | `Command.OK` | |
| `replace_prompt()` | Yes, No, All (`CM_CHANGE_ALL`), Cancel | |
| `FileDialog(title, directory, name="", pattern="*", ok_label=None, folders=False, buttons=(), select_name=None)` | `Command.OK`, Cancel, or a button of yours | `.chosen` (a `Path`) |
| `SearchDialog(replace=..., query=..., replacement=..., options=...)` (all required) | `Command.OK`, `CM_CHANGE_ALL` (Replace's Change all) | `.search_text`, `.replacement`, `.options` |
| `GotoLineDialog(line)` | `Command.OK` (only with a valid number) | `.line` |
| `InputDialog(title, label, text="", hint="", browse=None, ...)` | `Command.OK` | `.value` |
| `ColorsDialog(current, detected, depth="auto", sample=None)` | `Command.OK` | `.choice`, `.depth`; see [[Themes and Colors]] |

**Message boxes.** `buttons` is a list of `(label, command, id)`. A plain letter presses the button whose hotkey it is. `default` chooses the button that starts focused and that Enter presses. Point a question about something risky at its safe answer.

```python
box = MessageBox("Delete", "Delete 3 files?", [("~D~elete", Command.YES, "yes"), ("~C~ancel", Command.CANCEL, "no")],
                 default=1)
if await app.run_dialog(box) == Command.YES:
    ...
```

**File dialog.** Typing a folder goes into it; a wildcard (`*.py`) filters; `..` goes up. `folders=True` chooses a folder. `buttons` adds buttons that end the dialog with their own command. The name line is selected at first when `select_name=True`, or for all of an application's dialogs when it sets `FileDialog.SELECT_NAME = True`. `browse_into(dialog, line, title, pattern, start)` opens a file dialog over another dialog and writes the chosen path into its input line.

**Input dialog.** One line of text with its history (one per kind of question). `browse=(pattern, folder)` adds a Browse button.

## A dialog of your own

Subclass `TVDialog` and yield its controls from `compose_content()`. Use textual-vision's `Label`, `InputLine`, `Button`, `CheckBoxes` and `RadioButtons`, and TurboFrame's `HistoryInput`.

```python
class NameDialog(TVDialog):
    DEFAULT_CSS = "NameDialog { width: 50; height: 9; }"

    def __init__(self) -> None:
        super().__init__(title="New project")
        self.line = InputLine(max_len=80)
        self.name = ""

    def compose_content(self) -> ComposeResult:
        yield Label("~N~ame", link=self.line)
        yield HistoryInput(self.line, "project-name")
        with Horizontal(classes="dlg-buttons"):
            yield Button("O~K~", Command.OK, is_default=True, id="ok")
            yield Button("Cancel", Command.CANCEL, id="cancel")

    def valid(self, command: Command) -> bool:
        """Called before the dialog ends: False keeps it open."""
        if command == Command.OK:
            self.name = self.line.data.strip()
            return bool(self.name)
        return True
```

What its input lines hold joins their histories when it ends with anything but Cancel. `_Dialog` is an older name of `TVDialog`.

API: [[`turboframe.ui.dialogs`|API-turboframe.ui.dialogs]].
