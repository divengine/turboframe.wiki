# `turboframe.ui.commands`

Source: [turboframe/ui/commands.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/ui/commands.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

An application's commands, each defined once: its menu entry, its key, its status line item, its line in the command palette and in a local menu all come from one `CommandDef`, and so do whether it can run now and whether it is checked.

`DesktopApp` has this mixin. An application (or a mixin of it) lists its commands in `COMMAND_DEFS`:

```python
CM_WRAP = Command.USER + 1
COMMAND_DEFS = [CommandDef(CM_WRAP, "view.wrap", _("~W~ord wrap"), "alt+w", _("Wrap long lines"),
                       scope=EditorWindow, checkable=True)]
```

and builds its menus and status line from them: `self.menu_item(CM_WRAP)`, `self.status_item(CM_WRAP)`, `self.command_menu(CM_A, Separator(), CM_B)` for a local menu. Each command with a key gets a Textual binding (`command(n)`, priority, its id `command.<name>`); its action posts `CommandMessage(n)` to the application, as the menus do, so the application handles it where it handles the menu's.

A command runs only when `command_enabled(n)`:

- it was not disabled (`disable_commands`; `enable_commands` again);
- its `scope` (window or widget classes) holds the focus: the focus is inside one of them (the focus the
  menu bar found when it opened, while it is open);
- no dialog, local menu or palette is open, unless the command is `modal`;
- the application's `command_available(n)` says yes (a hook, for what only it knows: a file is open).

The menu bar asks just before a menu opens, and shows what cannot run greyed; a checked command (`set_checked`, or the application's `command_checked(n)` hook) gets Turbo Vision's check mark. Textual asks (`check_action`) before it runs a key's binding: a key whose command cannot run goes on to the focused widget, or to another command with that key in another scope. The status line's keys ask too, the command palette lists only what can run, and a local menu greys the rest.

`set_command_keys({"view.wrap": "ctrl+w"})` changes keys by name (a user's settings): an override is refused, and said why, when the name is unknown or the key is taken; the menus show the keys in force. Two commands may share a key only in scopes that never hold the focus together (neither class is the other or derives from it).

While a menu item is under the menu bar's bar, the status line shows the command's `hint`.

## Contents

[`CHECK`](#check), [`CommandDef`](#class-commanddef), [`CommandsMixin`](#class-commandsmixin), [`key_label`](#key_label), [`scopes_overlap`](#scopes_overlap)

### `CHECK`

`'√'`

### class `CommandDef`

```python
class CommandDef
CommandDef(command: int, name: str, title: str, key: str = '', hint: str = '', scope: Scope = None, checkable: bool = False, modal: bool = False)
```

One command: `command` (its number), `name` (stable: key overrides use it), `title` (the menu's text, with its `~hotkey~`), `key` (a Textual key, `""` for none), `hint` (the status line's text while its menu item is under the bar), `scope` (it runs only while the focus is inside one of these classes; None: anywhere), `checkable` (the menu shows whether it is on), `modal` (it runs over a dialog too).


### class `CommandsMixin`

```python
class CommandsMixin
```

Commands defined once (`COMMAND_DEFS`), their state, and what shows them. Mixed into `DesktopApp`.

- **`command_defs(cls) -> dict[int, CommandDef]`**: Every command of the class and its bases, by number (a subclass's definition wins).
- **`disable_commands(*commands: int) -> None`**: These commands cannot run (`enable_commands` again); their menu items grey.
- **`enable_commands(*commands: int) -> None`**
- **`set_checked(command: int, checked: bool = True) -> None`**: Whether a checkable command is on: the menu shows the check mark.
- **`is_checked(command: int) -> bool`**: Whether `command` is on: the application's `command_checked` when it says, else `set_checked`.
- **`command_checked(command: int) -> bool | None`**: The application's say on whether a checkable command is on now, from its own state (the active window's word wrap); None (the default): what `set_checked` said.
- **`command_available(command: int) -> bool`**: The application's say on whether `command` can run now (a file is open, there is a selection...): True by default. Asked often (before a menu opens, on each key): keep it quick.
- **`command_enabled(command: int) -> bool`**: Whether `command` can run now: not disabled, its scope holds the focus, no dialog over it (unless modal), and `command_available`.
- **`command_key(command: int) -> str`**: The key in force for `command` (`""`: none).
- **`set_command_keys(overrides: Mapping[str, str]) -> list[str]`**: Change commands' keys by name (`{"view.wrap": "ctrl+w"}`; `""` takes a key away). Returns why the overrides refused were refused (an unknown name, a command defined without a key, a key the menu bar keeps or another command has); the others are in force and the menus show them.
- **`command_problems() -> list[str]`**: What is wrong with the commands and the keys in force, the menu bar's Alt+letters included (an application's test asserts there is nothing).
- **`menu_item(command: int, param: Any = None) -> MenuItem`**: A menu item for a command of `COMMAND_DEFS`: its title and the key in force.
- **`status_item(command: int, text: str | None = None)`**: A status line item: `~F2~ Save` (`text`: the words after the key, the plain title by default).
- **`command_menu(*entries: int | Separator | MenuItem) -> Menu`**: A local menu (`pop_local_menu`) of commands, with what cannot run greyed and the checks shown.
- **`apply_command_state(menu: Menu) -> None`**: Grey what cannot run and mark what is checked, in `menu` and its submenus. Items of commands that are not in `COMMAND_DEFS` and that the application never enabled, disabled or checked keep what they had.
- **`command_hint(command: int) -> str`**
- **`check_action(action: str, parameters: tuple[object, ...]) -> bool | None`**: For the bindings of `COMMAND_DEFS` (`command(<number>)`): can the command run now. An application's own `command('NAME')` bindings (and its own `action_command`) are left to it, as before.
- **`action_command(command: int) -> None`**: A command's key: the command, as the menu posts it.

### `key_label`

```python
def key_label(key: str) -> str
```

A Textual key as menus write it: `ctrl+shift+f` is `Ctrl+Shift+F`, `delete` is `Del`.

### `scopes_overlap`

```python
def scopes_overlap(a: Scope, b: Scope) -> bool
```

Whether two scopes can hold the focus together: one is everywhere, or a class of one is (or derives from) a class of the other.
