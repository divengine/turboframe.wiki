# `turboframe.console.emulator`

Source: [turboframe/console/emulator.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/console/emulator.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

The emulator's protocol: bytes in, a screen of cells out (docs/console.md, 4.2).

An engine implements `Emulator` (`console.avt` with pyavt, in the `console` extra). Nothing else in the console knows the engine, so another one can replace it by passing the same conformance tests.

## Contents

[`Cell`](#class-cell), [`Cursor`](#class-cursor), [`Emulator`](#class-emulator), [`Style`](#class-style)

### class `Cell`

```python
class Cell(tuple)
```

One cell: its character (`""` for the second half of a wide one), its width (1, 2, or 0 for that second half) and its style.


### class `Cursor`

```python
class Cursor(tuple)
```

The cursor: column and row from 0, in the view, and whether the program shows it.


### class `Emulator`

```python
class Emulator(Protocol)
Emulator(*args, **kwargs)
```

A terminal's screen, fed with the program's output.

- **`feed(data: bytes) -> set[int]`**: Take the program's bytes (UTF-8, a character may be split between two calls); the rows of the view that changed.
- **`resize(cols: int, rows: int) -> None`**
- **`app_cursor_keys`** (property): Whether the program asked for application cursor keys (DECCKM).
- **`alternate_screen`** (property): Whether the program is on the alternate screen (full-screen programs).
- **`history_size() -> int`**: Rows kept above the view.
- **`row(index: int, back: int = 0) -> Sequence[Cell]`**: Row `index` of the view, looking `back` rows into the history (0: the view itself).
- **`text(back: int = 0) -> str`**: The view as text, a line per row, trailing spaces removed.

### class `Style`

```python
class Style(tuple)
```

A cell's colours and attributes; the default style is `Style()`.
