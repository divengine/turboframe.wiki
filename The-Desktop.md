# The Desktop

`DesktopApp` (`turboframe.ui.app`) is the base of a TurboFrame application. It is a textual-vision `Application`, so a Textual `App`, with everything a Turbo Vision desktop does before your own features.

![A TurboFrame desktop](images/desktop.png)

## What DesktopApp does for you

| It | So that |
|---|---|
| fixes Alt+letter and Alt+digit (`turboframe.ui.compat.fix_alt_keys`) | Alt+F opens File and Alt+1 brings window 1 up in terminals that send Esc and the key |
| starts in the theme and colour depth its store keeps, or in those you pass | Options > Colors' choice holds on the next start |
| registers the nine themes, with their `$tf-*` roles | your CSS and your code can use the roles |
| paints the desktop, the menus' active item and the hotkeys from the roles | the monochrome themes stay readable |
| repaints what code paints on a theme change | shadows, lists and diffs follow the theme |
| draws Turbo Vision's drop shadows (`ShadowScreen`) | menus, dialogs and windows cast them |
| uses `DropMenuBar` and `HintStatusLine` | F10 drops the first menu; the status line shows hints and a spinner |
| binds Alt+1..9 to the windows with those numbers | |
| lets processes start once mounted, and when it closes starts no more, waits for those being started, and kills what is left | nothing it started outlives it |

## Starting

```python
class MyApp(DesktopApp):
    TITLE = "My application"

    def __init__(self) -> None:
        self.colors_store = settings  # load() -> dict, save(dict): where "palette" and "colors" are kept
        super().__init__()            # reads colors_store: set it first
```

`DesktopApp(palette=None, colors=None)`: a theme name (`"modern-dark"`) and a colour depth (`"auto"`, `"truecolor"`, `"256"`, `"16"`) that override what the store keeps. A command-line option of yours can pass them through.

## The menu bar and the status line

Override textual-vision's `init_menu_bar()` and `init_status_line()`, as in [[Your First Application]].

![F10, the arrows, Alt+F and a letter](images/menus.gif)

- **`DropMenuBar`**: F10 opens the first menu at once, as Turbo Vision does.
- **`HintStatusLine`**: the status line's items, then a hint.
  - `app.hint(text)` writes the hint.
  - `with app.busy("Indexing"):` adds a spinner and a label while the block runs. Several can run at once: the line shows the latest.

## Commands

A command is an integer posted as a `CommandMessage` by a menu item, a status item, a button or your code (`app.post_message(CommandMessage(CM_X))`). textual-vision handles its own (`Command.QUIT`, `Command.MENU`...). Number yours from `Command.USER`:

```python
CM_OPEN = Command.USER + 1
CM_FIND = Command.USER + 2
check_commands([CM_OPEN, CM_FIND])  # ValueError on a duplicate, or one in TurboFrame's range
```

`FRAMEWORK_COMMANDS` (`Command.USER + 10000` to `+ 10999`) is TurboFrame's own range: `CM_CHANGE_ALL` and `CM_BROWSE` of the dialogs live there, so yours never clash with them. `check_commands` is in `turboframe.ui.desktop`.

**Handlers run on every class.** Textual calls `on_command_message` (and `on_mount`, `on_key`...) on every class of your application's hierarchy, the subclass's first, until one calls `message.prevent_default()`. Handle your commands in one place, prevent the default when you did, and let the rest reach textual-vision's handler. The tutorial's `handle()` pattern does exactly that.

## Windows

| Method | |
|---|---|
| `insert_window(window)` | textual-vision's: on the desktop, on top |
| `windows()` | the windows, bottom to top |
| `active_window()` | the one on top, or None |
| `free_number()` | the lowest number from 1 to 9 no window has (0: all taken) |
| `raise_window(window)` | bring it up; override it to update your status line |
| `action_window(n)` | Alt+n |
| `cycle_windows(forward=True)` | F6 (forward) and Shift+F6 |
| `desktop.tile()`, `desktop.cascade()` | textual-vision's arrangements |

See [[Windows and Lists]] for the windows themselves.

## Dialogs

`await app.run_dialog(dialog)`, from a worker, runs a dialog modally and returns the command it ended with; `app.dialog_open()` says whether one is up. See [[Dialogs]].

## Closing

`DesktopApp.on_unmount` stops new processes from starting, waits for those being started, and kills those still running (see [[Processes]]). Your own `on_unmount` runs too, before it. Stop your servers there.

## Alt keys in the terminal

Many terminals send Alt+F as two bytes, Esc and `f`. Textual reads that as two keys. `fix_alt_keys()` makes Textual read Esc followed at once by a letter or a digit as Alt+that key. `DesktopApp` calls it; an application that does not use `DesktopApp` calls it once, before its `App` starts. It is idempotent. On macOS, Option+digit no longer types its symbol in a text field.

API: [[`turboframe.ui.app`|API-turboframe.ui.app]], [[`turboframe.ui.desktop`|API-turboframe.ui.desktop]], [[`turboframe.ui.compat`|API-turboframe.ui.compat]].

## A command palette, a language dialog, recent files

- `turboframe.ui.palette.PaletteMixin`: Go to file (the folder's files, the recent ones first) and a palette of every menu command, both ranked by fuzzy matching. Bind `palette()` and `palette(commands=True)` to your keys (Ctrl+P and Alt+P, for example); `palette_items`, `palette_open` and `palette_run` are the hooks.
- `turboframe.ui.language.LanguageMixin`: Options > Language over your `Domain` (see [[Languages]]), stored in your store under `"language"`, applied at the next start with `choose_language(setting=...)`.
- `turboframe.recent.Recent(store)`: recently opened folders and files, at most `limit` of each.
- Scroll bars draw whole-cell thumbs, as Turbo Vision's, because Textual's eighth-cell glyphs are not CP437 (see [[Glyphs]]); `DesktopApp.CELL_SCROLLBARS = False` keeps Textual's.

API: [[`turboframe.ui.palette`|API-turboframe.ui.palette]], [[`turboframe.ui.language`|API-turboframe.ui.language]], [[`turboframe.recent`|API-turboframe.recent]].
