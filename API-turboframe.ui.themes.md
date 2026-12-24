# `turboframe.ui.themes`

Source: [turboframe/ui/themes.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/ui/themes.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

Colour themes: every colour a Turbo Vision desktop draws, in one place.

A theme (`Palette`) has four parts:

- `ansi`: its 16 colours, by the names of the BIOS text-mode slots (black,
  blue, ... yellow, white). File marks and the Borland themes speak in slots.
- `chrome`: the Textual theme of textual-vision's widgets (menus, dialogs,
  buttons, frames, status line). The Borland themes are textual-vision's own.
- `ui`: the roles of the desktop's windows (desktop, editor, output, debug
  and help windows, lists, progress bar, shadow...). Each is a slot name or a
  `#RRGGBB`; the CSS sees them as `$tf-<role>` and the code asks
  `palette.colour(role)`.
- `syntax`: the colours of the syntax roles (keyword, variable, string...).
  `TOKENS` says which role, and which attributes, each token kind takes,
  the same in every theme: a theme only chooses colours.

TurboFrame registers only the token kinds it draws itself (diagnostics and diffs). An application registers its own with `token()` when it starts (its lexer's or tree-sitter's names), and its phosphor attributes in `PHOSPHOR_ATTRS`. An application whose CSS says `$myapp-<role>` calls `add_css_alias("myapp")` and keeps it.

Colours are written in full RGB; Textual (through Rich) sends them as the terminal can show them: true colour, the 256-colour cube or the 16 ANSI colours (`set_ansi16`), by what the terminal says it supports.

## Contents

[`BUILT_IN`](#built_in), [`CGA`](#cga), [`CONSOLE_SLOTS`](#console_slots), [`CSS_PREFIX`](#css_prefix), [`DEFAULT`](#default), [`DEPTHS`](#depths), [`DEPTH_LABELS`](#depth_labels), [`MIN_CONTRAST`](#min_contrast), [`NO_COLOR_THEME`](#no_color_theme), [`PHOSPHORS`](#phosphors), [`PHOSPHOR_ATTRS`](#phosphor_attrs), [`SLOTS`](#slots), [`SYNTAX_ROLES`](#syntax_roles), [`THEMES`](#themes), [`TOKENS`](#tokens), [`UI_ROLES`](#ui_roles), [`WINDOW_PALETTES`](#window_palettes), [`WINDOW_ROLES`](#window_roles), [`Palette`](#class-palette), [`Phosphor`](#class-phosphor), [`add_css_alias`](#add_css_alias), [`ansi16`](#ansi16), [`current`](#current), [`base_of`](#base_of), [`derive`](#derive), [`get`](#get), [`is_colour`](#is_colour), [`legibility_problems`](#legibility_problems), [`load_user_themes`](#load_user_themes), [`recolour`](#recolour), [`register`](#register), [`set_ansi16`](#set_ansi16), [`theme_data`](#theme_data), [`theme_from_data`](#theme_from_data), [`token`](#token), [`treesitter_tokens`](#treesitter_tokens), [`unregister`](#unregister), [`use`](#use)

### `BUILT_IN`

`frozenset (9 entries)`

### `CGA`

`dict (16 entries)`

### `CONSOLE_SLOTS`

`tuple (16 entries)`

### `CSS_PREFIX`

`'tf'`

### `DEFAULT`

`'turbo-pascal'`

### `DEPTHS`

`{'auto': 'auto', 'truecolor': 'truecolor', '256': '256', '16': 'standard'}`

### `DEPTH_LABELS`

`dict (4 entries)`

### `MIN_CONTRAST`

`3.0`

### `NO_COLOR_THEME`

`'phosphor-white'`

### `PHOSPHORS`

`dict (5 entries)`

### `PHOSPHOR_ATTRS`

`{'diag.error': {'bold': True}, 'diag.warning': {'underline': True}, 'diff.del': {'strike': True}}`

### `SLOTS`

`tuple (16 entries)`

### `SYNTAX_ROLES`

`tuple (41 entries)`

### `THEMES`

`dict (9 entries)`

### `TOKENS`

`dict (7 entries)`

### `UI_ROLES`

`tuple (87 entries)`

### `WINDOW_PALETTES`

`('blue', 'cyan', 'gray', 'red', 'magenta', 'green')`

### `WINDOW_ROLES`

`tuple (12 entries)`

### class `Palette`

```python
class Palette
Palette(name: str, label: str, description: str, ansi: Mapping[str, str], chrome: Theme, ui: Mapping[str, str], syntax: Mapping[str, str], ansi16_slots: tuple[str, ...] | None = None, token_attrs: Mapping[str, Mapping[str, bool]] = <factory>, marks: bool = False, menu_active: str | None = None, hotkey_style: str = 'none', windows: Mapping[str, Mapping[str, str]] = <factory>, _styles: dict = <factory>)
```

Palette(name: 'str', label: 'str', description: 'str', ansi: 'Mapping[str, str]', chrome: 'Theme', ui: 'Mapping[str, str]', syntax: 'Mapping[str, str]', ansi16_slots: 'tuple[str, ...] | None' = None, token_attrs: 'Mapping[str, Mapping[str, bool]]' = <factory>, marks: 'bool' = False, menu_active: 'str | None' = None, hotkey_style: 'str' = 'none', windows: 'Mapping[str, Mapping[str, str]]' = <factory>, _styles: 'dict' = <factory>)

- **`hex(colour: str) -> str`**: A slot name or a `#RRGGBB`, as `#RRGGBB` (as the terminal's 16 colours, when that is all it has: see `set_ansi16`).
- **`slot_of(value: str) -> str`**: The slot of this palette a `#RRGGBB` is, or is nearest to.
- **`slot16_of(value: str) -> str`**: The slot `value` becomes with 16 colours: its own (`slot_of`), or for a monochrome theme the nearest of the few it may use, by light (so it stays one hue, never another).
- **`snap(value: str) -> str`**: `value` as its slot's CGA colour: Rich sends exactly that ANSI colour.
- **`colour(role: str) -> str`**: The `#RRGGBB` of a UI role (or a syntax role).
- **`style(fg: str | None = None, bg: str | None = None, **attrs: bool) -> Style`**: A Rich style from roles.
- **`token_styles() -> dict[str, Style]`**: Token kind -> style, for the editor and everything that shows code.
- **`window_roles(palette: str) -> dict[str, str]`**: The `#RRGGBB` of each of `WINDOW_ROLES` in window palette `palette` (one of `WINDOW_PALETTES`): the theme's own, else the fallback (see `_window_fallback`).
- **`textual_theme() -> Theme`**: The chrome, with the roles as `$tf-<role>` variables (and as `$<alias>-<role>`, for each `add_css_alias`).

### class `Phosphor`

```python
class Phosphor
Phosphor(bg: str, panel: str, raised: str, mid: str, dim: str, text: str, bright: str, max: str, slots16: tuple[str, ...])
```

Phosphor(bg: 'str', panel: 'str', raised: 'str', mid: 'str', dim: 'str', text: 'str', bright: 'str', max: 'str', slots16: 'tuple[str, ...]')


### `add_css_alias`

```python
def add_css_alias(prefix: str) -> None
```

The roles are `$<prefix>-<role>` too, for an application whose CSS already says so.

### `ansi16`

```python
def ansi16() -> bool
```

### `current`

```python
def current() -> Palette
```

The palette of the running app (one app runs at a time).

### `base_of`

```python
def base_of(name: str) -> str
```

The built-in theme `name` was made from (a built-in theme: itself).

### `derive`

```python
def derive(base: Palette, name: str, label: str = '', description: str = '', *, ansi: Mapping[str, str] | None = None, ui: Mapping[str, str] | None = None, syntax: Mapping[str, str] | None = None) -> Palette
```

A theme made from `base` with some colours changed: `ansi` slots, `ui` roles, `syntax` roles (each a slot name or a `#RRGGBB`). The chrome (menus, dialogs, buttons) and the window palettes stay `base`'s. ValueError: an unknown role or slot, or not a colour.

### `get`

```python
def get(name: str | None) -> Palette
```

### `is_colour`

```python
def is_colour(value: object) -> bool
```

A slot name (`"blue"`) or a `#RRGGBB`.

### `legibility_problems`

```python
def legibility_problems(palette: Palette, *, no_colour: bool = True) -> list[str]
```

Where `palette` cannot be read in a colour mode TurboFrame supports, as `mode: fg on bg`; empty when it can. With 16 colours a text and its background must not become the same ANSI colour (`slot16_of`); without colour (`NO_COLOR`, where Textual draws in greys) their greys must keep `MIN_CONTRAST`; and a selection must not take its window's own background. `no_colour=False` leaves out the greys, for a theme that is not meant for `NO_COLOR` (the desktop starts in `NO_COLOR_THEME` there). The theme editor shows these; a test asserts that an application's themes have none. The mode's name is translated.

### `load_user_themes`

```python
def load_user_themes(items, app=None) -> list[str]
```

Register the themes `items` holds (`theme_data`'s, from settings); returns why any was refused.

### `recolour`

```python
def recolour(theme: Theme, table: Mapping[str, str], name: str) -> Theme
```

`theme` (in CGA colours) with each CGA colour replaced by its slot in `table`.

### `register`

```python
def register(palette: Palette, app=None, *, base: str | None = None) -> None
```

`palette` among the themes (Options > Colors lists it), and in `app`'s Textual themes when given; `base`: the built-in theme it was made from (`base_of`). ValueError: it would take a built-in theme's name.

### `set_ansi16`

```python
def set_ansi16(only16: bool) -> None
```

With 16 colours, each colour goes to the slot it stands for in its palette (Campbell's light green stays light green, modern-dark's surfaces black), not to the ANSI colour nearest in RGB, which loses what it meant.

### `theme_data`

```python
def theme_data(palette: Palette, base: str | None = None) -> dict
```

A user's theme as settings keep it: its base (`base_of` by default) and only the colours that differ from it.

### `theme_from_data`

```python
def theme_from_data(data: Mapping) -> Palette
```

The theme `theme_data` gave (ValueError: not one, or its base is unknown).

### `token`

```python
def token(fg: str | None, *kinds: str, bg: str | None = None, **attrs: bool) -> None
```

Each of `kinds` takes the syntax role `fg` (and `bg`) and `attrs` (bold, italic...).

### `treesitter_tokens`

```python
def treesitter_tokens(prefix: str = '') -> None
```

Register the capture names of Textual's tree-sitter highlight queries (Python, XML, HTML, JavaScript, CSS, JSON, YAML, TOML, Markdown, SQL, Bash...) as token kinds, each with its syntax role, `prefix` before each name (an application whose own highlighter renames them: `"ts."`). `turboframe.ui.editor` registers them without a prefix.

### `unregister`

```python
def unregister(name: str, app=None) -> None
```

Take a user's theme away (a built-in one stays).

### `use`

```python
def use(name: str) -> Palette
```
