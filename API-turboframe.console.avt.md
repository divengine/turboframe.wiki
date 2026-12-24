# `turboframe.console.avt`

Source: [turboframe/console/avt.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/console/avt.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

The emulator, on pyavt (asciinema's avt engine), in the `console` extra (docs/console.md, 4.2 and 8).

The only module of TurboFrame that imports `avt`. It turns the program's bytes into the cells of the `Emulator` protocol:

- the bytes are decoded as UTF-8 incrementally (a character split between two calls stays whole; invalid bytes
  become U+FFFD) and put in composed form (NFC), so a letter and its accent written apart take one cell, as the
  program counted them;
- the second half of a wide character is `Cell("", 0)`;
- `alternate_screen` follows modes 47, 1047 and 1049, which the engine does not report;
- the history is read only when a row of it is asked for, and kept until the next `feed`.

What the engine does not do is not hidden: a combining mark with no composed form takes a cell of its own, and joined emoji may take more cells than in other terminals.

## Contents

[`AvtEmulator`](#class-avtemulator)

### class `AvtEmulator`

```python
class AvtEmulator
AvtEmulator(cols: int = 80, rows: int = 24, scrollback: int = 1000)
```

A screen of `cols` by `rows` with `scrollback` rows of history, on pyavt.

- **`feed(data: bytes) -> set[int]`**
- **`resize(cols: int, rows: int) -> None`**
- **`history_size() -> int`**
- **`row(index: int, back: int = 0) -> Sequence[Cell]`**
- **`text(back: int = 0) -> str`**
