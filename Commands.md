# Commands

`turboframe.ui.commands` lets you define each command once. Its menu item, key, status line item, hint, line in the command palette and line in a local menu all come from that one definition. So do whether it can run now and whether it is checked.

| | |
|---|---|
| Use it for | menus, keys and a status line that always agree; greying what cannot run; one key that does different things in different windows; keys your users change |
| Import | `from turboframe.ui.commands import CommandDef` (`DesktopApp` already has the rest) |
| Needs | nothing beyond TurboFrame |
| Example | [examples/commands/commands_desk.py](https://github.com/divengine/turboframe/blob/main/examples/commands/commands_desk.py); the catalog defines its own commands this way |

![The View menu over a note: Word wrap checked, its key, its hint in the status line](images/commands.png)

## Define them

```python
CM_SAVE, CM_WRAP, CM_CLEAR = (Command.USER + n for n in range(1, 4))

class Notes(DesktopApp):
    COMMAND_DEFS = [
        CommandDef(CM_SAVE, "notes.save", "~S~ave", "f2", "Keep the note's text", scope=NoteWindow),
        CommandDef(CM_WRAP, "view.wrap", "~W~ord wrap", "f8", "Wrap long lines", scope=NoteWindow,
                   checkable=True),
        CommandDef(CM_CLEAR, "log.clear", "~C~lear log", "ctrl+l", "Take every line out", scope=LogWindow),
        CommandDef(Command.QUIT, "app.quit", "E~x~it", "alt+x", "Leave"),
    ]

    def init_menu_bar(self):
        return Menu([SubMenu("~F~ile", self.menu_item(CM_SAVE), Separator(), self.menu_item(Command.QUIT)),
                     SubMenu("~V~iew", self.menu_item(CM_WRAP))])

    def init_status_line(self):
        return [StatusDef(0, 0xFFFF, [self.status_item(CM_SAVE), self.status_item(Command.QUIT)])]
```

`CommandDef(command, name, title, key, hint, scope=None, checkable=False, modal=False)`:

| Field | |
|---|---|
| `command` | the number your `on_command_message` already handles |
| `name` | stable; keys are changed by it |
| `title` | the menu's text, with its `~hotkey~` |
| `key` | a Textual key (`"f2"`, `"ctrl+s"`); `""` for none |
| `hint` | shown in the status line while the command's menu item is under the bar |
| `scope` | window or widget classes: the command runs only while the focus is inside one of them |
| `checkable` | the menu shows √ when it is on |
| `modal` | it also runs while a dialog is open |

Each command with a key gets a Textual binding. It posts the same `CommandMessage` the menu posts, so you handle it in `on_command_message` as before. It is not a second dispatcher. The class is refused when two commands have the same number or name, or the same key in scopes that overlap, or when a key is F10 or an Alt+digit (the menu bar's and the windows' numbers).

## Whether it can run

`command_enabled(n)` is false when:

- you disabled it (`disable_commands(n)`; `enable_commands(n)` again);
- its `scope` does not hold the focus;
- a dialog, local menu or palette is open, unless the command is `modal`;
- your `command_available(n)` says no.

```python
def command_available(self, command):
    if command == CM_SAVE:
        note = self.note()
        return note is not None and note.modified
    return True
```

What cannot run is greyed when a menu opens, left out of the command palette and greyed in a local menu. Its key goes on to the focused widget, or to the command with the same key in another scope: Ctrl+L above empties a note in a note window and clears the log in the log window. The status line's key for it does nothing. While a menu is open, the keys belong to the menu.

## Checked

`set_checked(n, True)`, or say it from your own state:

```python
def command_checked(self, command):
    if command == CM_WRAP:
        note = self.note()
        return note is not None and note.text.soft_wrap
    return None
```

## Local menus and the palette

`self.command_menu(CM_SAVE, Separator(), CM_WRAP)` is a menu for `pop_local_menu`, with what cannot run greyed and the checks shown. The [[Command Palette]] lists what can run, including commands that are on no menu, with the keys in force.

## Keys by name

```python
problems = self.set_command_keys({"notes.save": "ctrl+s", "view.wrap": ""})  # "" takes a key away
```

It goes through Textual's keymap. It refuses, and says why, an unknown name, a command defined without a key, F10, an Alt+digit, a menu's Alt+letter, or a key another command has. The menus and the status line show the keys in force. `command_problems()` lists what is wrong with the keys in force; an application's test can assert it is empty.

### The user changes them: Options > Keys

On `main`, after v0.6.0: `turboframe.ui.keymap`. The dialog lists every command of `COMMAND_DEFS` with its key in force (a `*` where it is not the command's own); typing filters. Enter (or Change) asks for the new key, which is pressed, not typed (Esc gives up); a key the menu bar keeps or another command has is refused, and the dialog says whose. Remove takes a key away, Default gives the command's own back. OK puts the keys in force.

```python
from turboframe.ui.keymap import edit_keys

keys = await edit_keys(app)          # from a worker; None: cancelled
if keys is not None:
    settings.set("keys", keys)       # what differs from COMMAND_DEFS, by name

# at the next start
problems = app.set_command_keys(settings.values.keys)
```

## The focus a window gets back

When a window comes up (Alt+number, F6, a click, or the one left on top when another closes), the focus goes back to the widget that had it in that window, else to its first widget that takes it. This holds for every `DesktopApp`, with or without `COMMAND_DEFS`.
