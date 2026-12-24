# `turboframe.ui.colorpicker`

Source: [turboframe/ui/colorpicker.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/ui/colorpicker.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

Choosing a colour, or a colour with a background and attributes, as Turbo Vision's colour dialog did (#19).

Neither Textual nor textual-vision has a colour picker; this is TurboFrame's own:

- `ColorGrid`: the 16 colours of the theme in force, four by four, in their BIOS order (black, blue, green,
  cyan, red, magenta, brown, light gray, then their bright ones). The arrows move, and the colour under the
  marker is the grid's `value` (a slot name). It draws each colour as the theme shows it, so on a terminal of
  16 colours it is the terminal's own; the name of the colour under the marker is written below, which keeps
  the choice readable on a monochrome terminal too.
- `Attribute`: a foreground, a background (each a slot name, a `#RRGGBB` or `"default"`) and bold,
  italic, underline and reverse. `style()` is the Rich style, through the theme in force; `str()` a Rich
  style string (`"bold #FFFF55 on #0000AA"`); `Attribute.parse` reads one back.
- `ColorDialog`: a grid for the text, one for the background, a line for each where a slot name or a
  `#RRGGBB` can be typed (any colour, not only the 16), the attributes, and a sample that shows the result
  as it changes.

From a worker:

```python
colour = await pick_colour(app, "yellow")                       # "lightcyan", "#336699" or None
attribute = await pick_attribute(app, Attribute("yellow", "blue"))   # an Attribute or None
```

## Contents

[`DEFAULT`](#default), [`Attribute`](#class-attribute), [`ColorDialog`](#class-colordialog), [`ColorGrid`](#class-colorgrid), [`pick_attribute`](#pick_attribute), [`pick_colour`](#pick_colour), [`slot_label`](#slot_label)

### `DEFAULT`

`'default'`

### class `Attribute`

```python
class Attribute
Attribute(fg: str = 'default', bg: str = 'default', bold: bool = False, italic: bool = False, underline: bool = False, reverse: bool = False)
```

A foreground and a background (slot names, `#RRGGBB` or `"default"`) and attributes.

- **`style(palette: themes.Palette | None = None) -> Style`**: The Rich style, the slot names read in `palette` (the theme in force by default).
- **`parse(cls, text: str) -> Attribute`**: An attribute from words: `bold`, `italic`, `underline`, `reverse`, a colour, `on` and a background colour (`"bold yellow on blue"`, `"#336699"`). ValueError for anything else.

### class `ColorDialog`

```python
class ColorDialog(TVDialog)
ColorDialog(attribute: Attribute = Attribute(fg='default', bg='default', bold=False, italic=False, underline=False, reverse=False), *, title: str = '', background: bool = True, attributes: bool = True)
```

A colour for the text and, unless `background` is False, one for the background, with the attributes unless `attributes` is False. `attribute` is the result (the one given until OK).

- **`read() -> Attribute | None`**: What the controls say now, or None while a line holds something that is not a colour.
- **`valid(command: Command) -> bool`**

### class `ColorGrid`

```python
class ColorGrid(Widget)
ColorGrid(value: str | None = None, *, id: str | None = None)
```

The theme's 16 colours, four by four; `value` is the slot under the marker (None: a colour that is not one of them, typed in its line).

- **`action_move(step: int) -> None`**

### `pick_attribute`

```python
async def pick_attribute(app, attribute: Attribute = Attribute(fg='default', bg='default', bold=False, italic=False, underline=False, reverse=False), *, title: str = '') -> Attribute | None
```

A colour, a background and attributes, or None when cancelled. Call from a worker.

### `pick_colour`

```python
async def pick_colour(app, colour: str = 'default', *, title: str = '') -> str | None
```

One colour (a slot name or `#RRGGBB`), or None when cancelled. Call from a worker.

### `slot_label`

```python
def slot_label(colour: str) -> str
```

A colour as a person reads it: the slot's name translated, else the value as it is.
