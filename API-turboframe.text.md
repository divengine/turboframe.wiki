# `turboframe.text`

Source: [turboframe/text.py](https://github.com/divengine/turboframe/blob/v0.2.1/src/turboframe/text.py). Generated from the code of TurboFrame 0.2.1 by `tools/wiki_api.py`.

What a Turbo Vision screen can draw: ASCII and Turbo Vision's own characters (CP437).

A Turbo Vision screen is a grid of cells. A character some terminal or font draws two cells wide, or not at all, shifts its line and breaks the frames, on one platform and not on another. An application's own strings keep to ASCII and CP437 (its test calls `check_glyphs` on its sources); text that comes from elsewhere and must be drawn as it is shown goes through `screen_text`. Data the user owns (file names, records) keeps its Unicode.

## Contents

[`CP437`](#cp437), [`check_glyphs`](#check_glyphs), [`drawn_strings`](#drawn_strings), [`screen_text`](#screen_text)

### `CP437`

`frozenset (160 entries)`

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

### `screen_text`

```python
def screen_text(text: str) -> str
```

`text` safe for the grid: typography as ASCII, wide characters as `?`.
