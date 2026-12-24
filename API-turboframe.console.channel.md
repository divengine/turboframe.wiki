# `turboframe.console.channel`

Source: [turboframe/console/channel.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/console/channel.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

A console's channel: what carries the bytes between a program and the console (docs/console.md, 4.1).

A channel can be a local program on a pseudo-terminal (`console.local`), an SSH session an application brings (Turbops), or `FakeChannel` in tests. The console never knows which.

The rules a channel follows:

- `read()` returns at most `MAX_READ` bytes, and `b""` once the output ended (and on every read after).
- Backpressure: a channel reads ahead at most `MAX_AHEAD` bytes the console has not taken; past that it stops
  reading, so a program that floods the screen waits on its own writes.
- `write()` never waits; past `MAX_PENDING` bytes the program has not taken yet it raises `ChannelFull` and
  queues nothing of that call.
- A transport failure ends the output (`b""`) and is kept in `failure`; `read()` does not raise for it.
  `write()` and `resize()` on an ended or closed channel do nothing.
- Cancelling a pending `read()` loses no output. `close()` makes a pending `read()` return `b""`.
- `close()` ends the program, within `CLOSE_GRACE` seconds before forcing it, sets `exit_status` and never
  raises; calling it again waits for the same close.

`exit_status` and `failure` are read with `getattr(channel, name, None)` by the console, so a channel without them (Turbops's `SshChannel` today) still works, with an unknown status.

## Contents

[`CLOSE_GRACE`](#close_grace), [`MAX_AHEAD`](#max_ahead), [`MAX_PENDING`](#max_pending), [`MAX_READ`](#max_read), [`Channel`](#class-channel), [`ChannelFull`](#class-channelfull), [`FakeChannel`](#class-fakechannel)

### `CLOSE_GRACE`

`2.0`

### `MAX_AHEAD`

`1048576`

### `MAX_PENDING`

`1048576`

### `MAX_READ`

`65536`

### class `Channel`

```python
class Channel(Protocol)
Channel(*args, **kwargs)
```

Bytes both ways, and a size (the rules are in the module's docstring).

- **`async read() -> bytes`**: The next bytes the program wrote, at most `MAX_READ`; `b""` once the output ended.
- **`write(data: bytes) -> None`**: Send bytes to the program. Never waits; raises `ChannelFull` past the input limit.
- **`resize(cols: int, rows: int) -> None`**: Tell the program its terminal's new size.
- **`async close() -> None`**: End the channel and the program behind it, in bounded time. Never raises; idempotent.
- **`exit_status`** (property): How the program ended, once `close()` returned, if the channel knows; else None.

### class `ChannelFull`

```python
class ChannelFull(Exception)
```

`write()` would hold more than the channel's input limit: nothing of that call was queued.


### class `FakeChannel`

```python
class FakeChannel
FakeChannel(*, max_read: int = 65536, max_ahead: int = 1048576, max_pending: int = 1048576)
```

A channel for tests, with the rules of a real one and limits small enough to reach.

The test plays the program: `give()` what it writes, `take()` what it reads of its input, `end()` or `fail()` it. What the console sent is in `written` (each call) and `sent` (joined), the sizes in `sizes`. `ahead` is how much given output the console has not read; `give` past `max_ahead` raises `BufferError`, which is how a test sees backpressure (a real program would wait).

- **`give(data: bytes) -> None`**: The program writes `data`; nothing once the output ended.
- **`take(count: int | None = None) -> bytes`**: The program reads `count` bytes of its input (all of it by default), freeing room for `write()`.
- **`end(status: int | None = 0) -> None`**: The program ends with `status`: once the console read what was given, `read()` returns `b""`.
- **`fail(failure: str) -> None`**: The transport fails: the output ends, with `failure` kept and no status.
- **`async read() -> bytes`**
- **`write(data: bytes) -> None`**
- **`resize(cols: int, rows: int) -> None`**
- **`async close() -> None`**
- **`failure`** (property): Why the output ended, when the transport failed; else None.
- **`sent`** (property): Everything written, joined.
