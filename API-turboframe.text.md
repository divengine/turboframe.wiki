# `turboframe.text`

Source: [turboframe/text.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/text.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

What a Turbo Vision screen can draw: ASCII and Turbo Vision's own characters (CP437).

A Turbo Vision screen is a grid of cells. A character some terminal or font draws two cells wide, or not at all, shifts its line and breaks the frames, on one platform and not on another. An application's own strings keep to ASCII and CP437 (its test calls `check_glyphs` on its sources); text that comes from elsewhere and must be drawn as it is shown goes through `screen_text`. Data the user owns (file names, records) keeps its Unicode.

Widths are counted as Textual draws them, in cells, by grapheme (#22): what a person sees as one character (a letter and its accents, an emoji joined with ZWJ, a character and its variation selector) is never cut in two. `cell_width` measures, `graphemes` splits, `fit_cells` cuts a text to a number of cells and pads it. A wide character that does not fit whole is left out; padded, a space takes its cell, so the columns after it stay where they were.

## Contents

[`CP437`](#cp437), [`cell_width`](#cell_width), [`check_glyphs`](#check_glyphs), [`drawn_strings`](#drawn_strings), [`fit_cells`](#fit_cells), [`graphemes`](#graphemes), [`screen_text`](#screen_text)

### `CP437`

`frozenset (160 entries)`

### `cell_width`

```python
def cell_width(text: str) -> int
```

The cells `text` takes on the screen (a CJK character two, a combining accent none).

### `check_glyphs`

```python
def check_glyphs(source: Path, *, skip: tuple[str, ...] = ()) -> list[str]
```

Every character outside ASCII and CP437 in the strings of the `*.py` files under `source` (`skip`: file names left out, such as a translation table), as `path:line 'c' U+XXXX`. A test asserts it is empty.

### `drawn_strings`

```python
def drawn_strings(tree: ast.AST)
```

The string constants of a module, but not its docstrings.

### `fit_cells`

```python
def fit_cells(text: str, width: int, *, ellipsis: str = '...', pad: bool = False) -> str
```

`text` in at most `width` cells: cut between graphemes, with `ellipsis` at the end when it was cut and there is room for it, and with spaces up to `width` when `pad`. Never more cells than `width`.

### `graphemes`

```python
def graphemes(text: str) -> list[tuple[str, int]]
```

`text` as what a person sees as characters, each with its width in cells.

### `screen_text`

```python
def screen_text(text: str) -> str
```

`text` safe for the grid: typography as ASCII, wide characters as `?`.
