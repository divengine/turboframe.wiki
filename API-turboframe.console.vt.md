# `turboframe.console.vt`

Source: [turboframe/console/vt.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/console/vt.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

The VT adapter: what programs ask, and how keys, mouse and paste reach them (docs/console.md, 4.3).

Emulators draw; they do not answer. Programs ask where the cursor is, what the terminal is, which modes are set and which colours it uses, and some wait for the answer (vim on Windows stays blank without it). The adapter answers those questions with values it holds, never with text the program wrote. It also follows the modes the emulator does not report (the mouse, bracketed paste), keeps titles and every string sequence (OSC, DCS, APC, PM, SOS) off the screen, refuses the clipboard (OSC 52), and turns Textual's keys, the mouse and pastes into the bytes an xterm would send.

The program's output is read by a state machine whose state survives between reads, so a sequence split anywhere stays whole. What it holds is bounded whatever the program writes: a string past `MAX_STRING` bytes is discarded as it arrives, a CSI past `MAX_PARAMS` parameters or `MAX_DIGITS` digits in one is discarded whole.

It knows no engine, no channel and no Textual.

## Contents

[`MAX_DIGITS`](#max_digits), [`MAX_PARAMS`](#max_params), [`MAX_STRING`](#max_string), [`MOUSE_MODES`](#mouse_modes), [`Answers`](#class-answers), [`VtAdapter`](#class-vtadapter)

### `MAX_DIGITS`

`9`

### `MAX_PARAMS`

`32`

### `MAX_STRING`

`4096`

### `MOUSE_MODES`

`frozenset({1000, 1002, 1003})`

### class `Answers`

```python
class Answers
Answers(primary: bytes = b'\x1b[?62;22c', secondary: bytes = b'\x1b[>0;1;0c', foreground: tuple[int, int, int] = (204, 204, 204), background: tuple[int, int, int] = (0, 0, 0))
```

What the adapter says about the terminal: the primary and secondary device attributes, and the default foreground and background colours (OSC 10 and 11), which the console's view takes from the theme.


### class `VtAdapter`

```python
class VtAdapter
VtAdapter(emulator: Emulator, *, answers: Answers = Answers(primary=b'\x1b[?62;22c', secondary=b'\x1b[>0;1;0c', foreground=(204, 204, 204), background=(0, 0, 0)))
```

Between the program and the emulator: `feed` the program's output, send back what it returns; turn the user's keys, mouse and pastes into bytes for the program.

- **`modes`** (property): The private modes (`CSI ? n h`) the program has set.
- **`held`** (property): Bytes of the program's output held for a sequence not finished yet (bounded).
- **`feed(data: bytes) -> tuple[set[int], bytes]`**: Give the program's output to the emulator: the rows it changed, and the answers to send back.
- **`key(key: str, character: str | None) -> bytes`**: The bytes for a Textual key (`"ctrl+left"`, `"f5"`, `"a"`) and its character, or `b""` for a key a terminal does not send.
- **`paste(text: str) -> bytes`**: The bytes of a paste: line breaks as Enter, control characters removed, bracketed when the program asked (mode 2004), so a pasted `ESC [201~` cannot end the bracket early.
- **`paste_runs(text: str) -> bool`**: Would this paste press Enter by itself? Then the user is asked first.
- **`wants_mouse`** (property): Whether the program asked for the mouse.
- **`mouse(kind: str, button: int, x: int, y: int, *, shift: bool = False, alt: bool = False, ctrl: bool = False) -> bytes`**: The bytes for a mouse event, or `b""` when the program did not ask for it. `kind`: down, up, move, wheel_up or wheel_down; `button` 1 to 3, 0 for none; `x` and `y` from 0. SGR (1006) when asked, else X10, which cannot say a place past column or row 223.
