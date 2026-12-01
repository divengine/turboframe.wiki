# Themes and Colors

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

Textual's theme colours (`$primary`, `$surface`...) colour textual-vision's widgets. TurboFrame adds **roles** for what a desktop draws, such as `desktop`, `shadow`, `editor-bg`, `output-bg`, `help-bg`, `list-focused`, `progress-fill` and `dialog-frame`, and syntax roles: `keyword`, `string`, `comment`, `diff-add`... Every theme gives each role a colour. The full lists are `themes.UI_ROLES` and `themes.SYNTAX_ROLES`.

- **In CSS**: `$tf-<role>`.

  ```css
  MyPanel { background: $tf-output-bg; color: $tf-output-text; }
  ```

- **In code**: `themes.current().colour(role)` gives `#RRGGBB`, or the nearest of the 16 ANSI colours when the terminal has only those. `themes.current().hex(slot)` gives one of the 16 slots (`"lightcyan"`...).

An application whose CSS already uses a prefix of its own keeps it: `themes.add_css_alias("myapp")` defines `$myapp-<role>` too.

## Your own token kinds

A syntax highlighter of yours names its tokens (`"sql.keyword"`, `"sql.string"`); `token()` says which syntax role, and which attributes, each takes in every theme:

```python
themes.token("keyword", "sql.keyword", bold=True)
themes.token("string", "sql.string")
themes.PHOSPHOR_ATTRS.update({"sql.comment": {"italic": True}})  # on the monochrome screens

styles = themes.current().token_styles()  # token kind -> Rich Style, for your widget's render
```

TurboFrame registers only its own kinds: diagnostics (`diag.*`) and diffs (`diff.*`).

## Colour depth

Rich, and so Textual, sends colours as deep as the terminal says it can: true colour, 256 or 16. A terminal sometimes says less than it can (over ssh, `COLORTERM` is often lost). The colour depth (`themes.DEPTHS`: `auto`, `truecolor`, `256`, `16`) forces it, from the next start. With 16 colours, roles snap to the 16 ANSI colours (`set_ansi16`, which `DesktopApp` calls). Pass it as `DesktopApp(colors="256")`, or let Options > Colors keep it.

## Options > Colors

![Options > Colors](images/colors-dialog.png)

`ColorsMixin` (part of `DesktopApp`) gives `choose_colors()`. The dialog lists the themes, and each is seen the moment the cursor reaches it, the whole desktop included. Under the list is a sample you give, then the colour depth. OK keeps both in `colors_store` (`palette`, `colors`). Cancel goes back to the theme there was. A store that cannot save says so in a notification.

```python
class MyApp(DesktopApp):
    def colors_sample(self):
        return TextArea("SELECT name FROM users;", read_only=True)  # a widget the themes paint
```

## Shadows

Menus, dialogs and windows cast Turbo Vision's shadow: what is behind them, darkened, two cells to the right and one below. `ShadowScreen` draws them, and `install_shadows(screen)` gives any screen of yours the same. `shadow.enabled = False`, before the screens are made, turns them off. They post-process Textual's private compositor, so a Textual update could affect them: the switch is there for that.

## File marks

`turboframe.ui.icons.mark_for(path)` gives a file a one-cell ASCII mark and a colour, for a file tree: `@` for Python, `#` for Markdown, `<` for HTML... A mark is never two cells wide, so the tree keeps its width in every terminal. Add your own:

```python
icons.BY_EXTENSION.update({".sql": ("$", "lightgreen")})
icons.BY_NAME.update({"Makefile": ("!", "yellow")})
```

API: [[`turboframe.ui.themes`|API-turboframe.ui.themes]], [[`turboframe.ui.colors`|API-turboframe.ui.colors]], [[`turboframe.ui.shadow`|API-turboframe.ui.shadow]], [[`turboframe.ui.icons`|API-turboframe.ui.icons]].
