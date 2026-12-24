# `turboframe.ui.layout`

Source: [turboframe/ui/layout.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/ui/layout.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

The desktop's layout between runs: where each window was, its size, whether it was zoomed, and the order they were stacked in.

`capture(app)` gives it as plain data (JSON) for the application's store; `restore(app, layout)` puts the windows the application has opened again where the layout says. Windows are matched by a key: the window's `layout_key` when it has one (set it when titles change or repeat: a file's path), else its title. A window the layout does not know keeps its place; a key the desktop has no window for is skipped. A layout saved on a larger terminal is fitted into the desktop (`DeskTop.fit_windows`).

```python
def on_unmount(self):
    self.store.save({**self.store.load(), "layout": layout.capture(self)})
```

```python
def start(self):                       # once the windows are open
    layout.restore(self, self.store.load().get("layout"))
```

## Contents

[`LAYOUT_VERSION`](#layout_version), [`capture`](#capture), [`restore`](#restore), [`window_key`](#window_key)

### `LAYOUT_VERSION`

`1`

### `capture`

```python
def capture(app) -> dict[str, Any]
```

The layout of `app`'s desktop: its windows bottom to top, each with its key, place, size and zoom.

### `restore`

```python
def restore(app, layout: dict[str, Any] | None) -> list[Window]
```

Put `app`'s windows where `layout` (from `capture`) says, stacked in its order; returns the windows placed. Anything it does not understand (another version, a broken entry) is left alone.

### `window_key`

```python
def window_key(window: Window) -> str
```
