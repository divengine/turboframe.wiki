# `turboframe.console.session`

Source: [turboframe/console/session.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/console/session.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

A console's session: the pump between a channel, the VT adapter and an emulator (docs/console.md, 4.4).

`run()` reads the channel, feeds what it read to the adapter in pieces of at most `chunk` bytes, sends the adapter's answers back, and tells the view which rows changed, at most `fps` times a second. It reads the channel again only once it has fed what it read, so the channel's backpressure reaches the program; between two pieces it yields to the event loop, so keys are read while a program floods the screen.

The view's input goes through `send_key`, `send_paste` and `send_mouse`; `resize` tells the emulator and the program. `close()` ends `run()` and the channel; a closed session never writes again.

Only asyncio: no Textual, no engine, no channel type.

## Contents

[`ConsoleSession`](#class-consolesession)

### class `ConsoleSession`

```python
class ConsoleSession
ConsoleSession(channel: Channel, emulator: Emulator, *, chunk: int = 16384, fps: float = 20, answers: Answers = Answers(primary=b'\x1b[?62;22c', secondary=b'\x1b[>0;1;0c', foreground=(204, 204, 204), background=(0, 0, 0)))
```

One program in one console: `run()` until it ends; `close()` to end it.

- **`async run(changed: Callable[[set[int]], None]) -> int | None`**: Pump until the program's output ends (or `close()`); call `changed` with the rows to draw again. Returns the program's status, if the channel knows it.
- **`failure`** (property): Why the channel ended, when its transport failed (if the channel says).
- **`send_key(key: str, character: str | None) -> bool`**: A key, as Textual names it; False when it is not a key a terminal sends, or could not be sent.
- **`paste_runs(text: str) -> bool`**: Would this paste press Enter by itself? Then the view asks the user first.
- **`send_paste(text: str) -> bool`**: The whole paste, or nothing: False when the channel refused it (`ChannelFull`), never a part of it.
- **`send_mouse(kind: str, button: int, x: int, y: int, *, shift: bool = False, alt: bool = False, ctrl: bool = False) -> bool`**: A mouse event, when the program asked for the mouse (`VtAdapter.mouse`).
- **`resize(cols: int, rows: int) -> None`**: The view's new size, for the emulator and the program.
- **`async close() -> None`**: End the session: `run()` returns, the channel is closed. Idempotent.
