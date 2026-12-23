# Themes and Colors

| | |
|---|---|
| Use it for | the look of the whole desktop, colours in your own widgets, Options > Colors, shadows, file marks |
| Import | `from turboframe.ui import themes, icons, shadow`; `from turboframe.ui.colors import ColorsMixin` |
| Needs | nothing beyond TurboFrame |
| Extend | `$tf-*` roles in your CSS; `themes.token()` for your token kinds; `colors_sample()`; `icons.BY_EXTENSION` |

## The themes

Nine palettes (`turboframe.ui.themes.THEMES`), each a full Turbo Vision look:

| Name | |
|---|---|
| `turbo-pascal` (the default) | Turbo Vision's colours: gray menus, blue windows, yellow text |
| `turbo-c` | Turbo C 2.01's: as Turbo Pascal, white-on-black menu hotkeys |
| `free-pascal` | Turbo Vision's layout in Windows Terminal's Campbell colours |
| `modern-dark` | deep grays, light text and a blue accent, high contrast |
| `phosphor-white`, `phosphor-green`, `phosphor-green-black`, `phosphor-amber`, `phosphor-amber-black` | monochrome screens: nothing is told by hue, but by brightness, bold, italics, underline and strike-through |

| Turbo Pascal | Free Pascal | Modern dark |
|---|---|---|
| ![turbo-pascal](images/desktop.png) | ![free-pascal](images/theme-free-pascal.png) | ![modern-dark](images/theme-modern-dark.png) |
| **Phosphor amber** | **Phosphor green** | |
| ![phosphor-amber](images/theme-phosphor-amber.png) | ![phosphor-green](images/theme-phosphor-green.png) | |

`app.theme = "modern-dark"` switches. `DesktopApp` registers them all and repaints on a switch (see [[The Desktop]]).

## Colour roles

Textual's theme colours (`$primary`, `$surface`...) colour textual-vision's widgets. TurboFrame adds **roles** for what a desktop draws, such as `desktop`, `shadow`, `editor-bg`, `output-bg` (the Output and log windows), `debug-bg` (the debugger's), `help-bg`, `list-focused`, `progress-fill` and `dialog-frame`, and syntax roles: `keyword`, `string`, `comment`, `diff-add`... Every theme gives each role a colour. The full lists are `themes.UI_ROLES` and `themes.SYNTAX_ROLES`.

- **In CSS**: `$tf-<role>`.

  ```css
  MyPanel { background: $tf-output-bg; color: $tf-output-text; }
  ```

- **In code**: `themes.current().colour(role)` gives `#RRGGBB`, or the nearest of the 16 ANSI colours when the terminal has only those. `themes.current().hex(slot)` gives one of the 16 slots (`"lightcyan"`...).

An application whose CSS already uses a prefix of its own keeps it: `themes.add_css_alias("myapp")` defines `$myapp-<role>` too.

## Window palettes

Since 0.5.0. A window can take one of six generic palettes: `blue` (the default), `cyan`, `gray`, `red`, `magenta` and `green`. You name a palette, not colours, and every theme draws it in its own way:

```python
from turboframe.ui.windows import TVWindow

watches = TVWindow("Watches", number=3, palette="cyan")
alerts = TVWindow("Alerts", number=4, palette="red")
alerts.palette = "green"   # at any time; only that window changes
```

- **blue** is the window the theme always drew. A window without `palette=` looks exactly as before.
- The 16-colour themes (turbo-pascal, turbo-c, free-pascal) follow Turbo Vision: cyan is its debugger windows' colours (black title, white frame when active, black when not, the list black on cyan, the chosen item cyan on black), gray its dialog colours, and red, magenta and green are drawn by the same rules.
- **modern-dark** keeps its surfaces near neutral and tells each palette by its accent (frame, title, selection) and a faint tint.
- The **phosphor** themes have one hue, so the palettes differ by light: red is the loudest window (the brightest ground and frame), green the darkest. A phosphor screen cannot say "danger" by colour: say it in the title too.
- With **16 colours** only the 16-colour themes keep the six apart: modern-dark's tints and the phosphor light levels snap to the same few slots.

Only the window with the palette changes: its background and text, its frame (active and passive, title and controls) and the lists in it (the chosen item, and how it looks when the focus is elsewhere). Dialogs, consoles and editors keep their colours. The debugger's list windows use `cyan`. A subclass sets its own default with `PALETTE = "gray"`.

Each palette has the same roles (`themes.WINDOW_ROLES`), as `$tf-window-<palette>-<role>` in CSS (`$tf-window-red-frame`, `$tf-window-cyan-selected-bg`...) or `themes.current().window_roles("red")` in code. A theme of yours without them still gets all six: cyan from its `debug-*` roles, the others from Turbo Vision's colours in its 16 slots; give `windows={...}` to draw them your way. The roles, the rules and the full matrix (theme by palette) are in [docs/window-palettes.md](https://github.com/divengine/turboframe/blob/main/docs/window-palettes.md).

The demo shows the six at once: `python examples/palettes.py [theme]` (or `--web`). Options switches the theme, F6 and Shift+F6 change the active window, and Window > Palette gives the active window another palette.

| Turbo Pascal | Free Pascal |
|---|---|
| ![palettes in turbo-pascal](images/palettes-turbo-pascal.png) | ![palettes in free-pascal](images/palettes-free-pascal.png) |
| **Modern dark** | **Phosphor amber** |
| ![palettes in modern-dark](images/palettes-modern-dark.png) | ![palettes in phosphor-amber](images/palettes-phosphor-amber.png) |

## Your own token kinds

A syntax highlighter of yours names its tokens (`"sql.keyword"`, `"sql.string"`); `token()` says which syntax role, and which attributes, each takes in every theme:

```python
themes.token("keyword", "sql.keyword", bold=True)
themes.token("string", "sql.string")
themes.PHOSPHOR_ATTRS.update({"sql.comment": {"italic": True}})  # on the monochrome screens

styles = themes.current().token_styles()  # token kind -> Rich Style, for your widget's render
```

TurboFrame registers its own kinds: diagnostics (`diag.*`), diffs (`diff.*`), and, when `turboframe.ui.editor` is imported, the capture names of Textual's tree-sitter grammars (`keyword`, `string`, `function.call`...), which colour the editor. `themes.treesitter_tokens(prefix)` registers those names again with a prefix, for a highlighter of yours that renames them (`"ts."`).

## Colour depth

Rich, and so Textual, sends colours as deep as the terminal says it can: true colour, 256 or 16. A terminal sometimes says less than it can (over ssh, `COLORTERM` is often lost). The colour depth (`themes.DEPTHS`: `auto`, `truecolor`, `256`, `16`) forces it, from the next start. With 16 colours, roles snap to the 16 ANSI colours (`set_ansi16`, which `DesktopApp` calls). Pass it as `DesktopApp(colors="256")`, or let Options > Colors keep it.

## Options > Colors

![Options > Colors](images/colors-dialog.png)

`ColorsMixin` (`turboframe.ui.colors`, part of `DesktopApp`) gives `choose_colors()`. The dialog lists the themes, and each is seen the moment the cursor reaches it, the whole desktop included. Under the list is a sample you give, then the colour depth. OK keeps both in `colors_store` (`palette`, `colors`; see [[Settings and Recent Files]]). Cancel goes back to the theme there was. A store that cannot save says so in a notification. Without a store, the choice lasts for the session.

TurboFrame has no command for it: number one of yours, put it in your Options menu, and call `choose_colors()` from a worker.

```python
from textual import work
from textual.widgets import TextArea
from textual_vision.constants import Command
from textual_vision.menus import MenuItem

from turboframe.ui.app import DesktopApp

CM_COLORS = Command.USER + 3


class MyApp(DesktopApp):
    def colors_sample(self):
        return TextArea("SELECT name FROM users;", read_only=True)  # a widget the themes paint

    def on_command_message(self, message) -> None:
        if message.command == CM_COLORS:              # MenuItem("~C~olors...", CM_COLORS)
            message.stop()
            self.colors()

    @work
    async def colors(self) -> None:
        await self.choose_colors()
```

## Themes of your users

On `main`, after v0.6.0. A user's theme is made from one of TurboFrame's, with some colours changed: the 16 slots (`ansi`), the `$tf-*` roles (`ui`) and the syntax roles. The menus' and dialogs' own colours and the window palettes stay the base theme's.

```python
from turboframe.ui import themes

dusk = themes.derive(themes.get("turbo-pascal"), "dusk", ui={"desktop": "#203040", "editor-bg": "blue"})
themes.register(dusk, app, base="turbo-pascal")   # Options > Colors lists it
app.theme = "dusk"
themes.theme_data(dusk)    # {"name": "dusk", "label": "dusk", "base": "turbo-pascal", "ui": {...}}: to keep
problems = themes.load_user_themes(settings.values.themes, app)   # at the next start, before app.theme = ...
```

![The theme editor: the dialog's frame already yellow, the colour applied a moment ago](images/settings.png)

**Options > Edit theme** (`turboframe.ui.themeeditor`) edits one: every colour in a list (typing filters), Enter on one, then a slot name (`blue`, `yellow`...) or `#RRGGBB` and Enter: the whole desktop is painted in the theme at once. Pick... chooses the colour in the colour dialog instead ([[Charts, Colors and Images|Charts-Colors-and-Images]]). OK keeps it under its Name (small letters, digits and dashes; never a built-in theme's), Cancel goes back to the theme there was.

```python
from turboframe.ui.themeeditor import edit_theme

palette = await edit_theme(app)      # from a worker; None: cancelled
if palette is not None:
    kept = [t for t in settings.values.themes if t["name"] != palette.name]
    settings.update({"themes": kept + [themes.theme_data(palette)], "theme": palette.name})
```

[examples/settings](https://github.com/divengine/turboframe/blob/main/examples/settings/settings_desk.py) keeps both for the next start.

## Shadows

Menus, dialogs and windows cast Turbo Vision's shadow: what is behind them, darkened, two cells to the right and one below. `ShadowScreen` (`turboframe.ui.shadow`) draws them, and `install_shadows(screen)` gives any screen of yours the same (the local menu uses it). `shadow.enabled = False` (`from turboframe.ui import shadow`), before the screens are made, turns them off. A widget of yours casts one when it has `tv_shadow = True`, as the completion list does. They post-process Textual's private compositor, so a Textual update could affect them: the switch is there for that.

## File marks

`turboframe.ui.icons.mark_for(path)` gives a file a one-cell ASCII mark and a colour, for a file tree: `@` for Python, `#` for Markdown, `<` for HTML... A mark is never two cells wide, so the tree keeps its width in every terminal. Add your own:

```python
from turboframe.ui import icons

icons.BY_EXTENSION.update({".sql": ("$", "lightgreen")})
icons.BY_NAME.update({"Makefile": ("!", "yellow")})
```

API: [`turboframe.ui.themes`](API-turboframe.ui.themes), [`turboframe.ui.colors`](API-turboframe.ui.colors), [`turboframe.ui.shadow`](API-turboframe.ui.shadow), [`turboframe.ui.icons`](API-turboframe.ui.icons).
