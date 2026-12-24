# `turboframe.ui.themeeditor`

Source: [turboframe/ui/themeeditor.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/ui/themeeditor.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

Options > Edit theme: a theme of the user's, made from one of TurboFrame's (#17).

The list holds every colour a theme gives: the 16 `ansi` slots, the `ui` roles (`$tf-*`) and the `syntax` roles; typing filters it. Enter on a role puts its colour in the Colour line; a slot name (`blue`, `yellow`...) or a `#RRGGBB` there, and Enter (or Apply), changes it, and the whole desktop is painted in the theme at once; Pick... chooses it in the colour dialog (`ui.colorpicker`). OK keeps the theme under its Name (letters, digits and dashes; never a built-in theme's); Cancel goes back to the theme there was. The menus' and dialogs' own colours (the chrome) and the window palettes stay the base theme's. A change that makes a text unreadable with 16 colours or without colour (`themes.legibility_problems`, #22) is made, and the line under the list says so.

From a worker:

```python
palette = await edit_theme(app)                       # None: cancelled
if palette is not None:
    kept = [t for t in settings.values.themes if t["name"] != palette.name]
    settings.set("themes", kept + [themes.theme_data(palette)])
    settings.set("theme", palette.name)
```

At the next start: `themes.load_user_themes(settings.values.themes, app)` before `app.theme = ...`.

## Contents

[`CM_THEME_APPLY`](#cm_theme_apply), [`CM_THEME_PICK`](#cm_theme_pick), [`ThemeEditorDialog`](#class-themeeditordialog), [`edit_theme`](#edit_theme)

### `CM_THEME_APPLY`

`10322`

### `CM_THEME_PICK`

`10323`

### class `ThemeEditorDialog`

```python
class ThemeEditorDialog(TVDialog)
ThemeEditorDialog(app, base: str | None = None)
```

Edits the colours of a theme made from `base` (the theme in force by default). After OK, `palette` is the theme, named; `edit_theme` registers it.

- **`lines() -> list[str]`**
- **`say(text: str) -> None`**
- **`theme(name: str) -> themes.Palette`**: The theme as it stands, named `name`.
- **`pick(index: int) -> None`**: Role `index` to change: its colour in the Colour line, the focus there.
- **`apply() -> bool`**
- **`preview() -> None`**: The whole desktop in the theme as it stands.
- **`async pick_colour() -> None`**: The colour dialog for the role chosen; its colour applied (a slot as its #RRGGBB for an ansi slot).
- **`valid(command: Command) -> bool`**

### `edit_theme`

```python
async def edit_theme(app, base: str | None = None) -> themes.Palette | None
```

The theme editor; OK registers the theme, puts it in force and returns it (`themes.theme_data` makes it something to keep), Cancel puts back the theme there was and returns None. Call from a worker.
