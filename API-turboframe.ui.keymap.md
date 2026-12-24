# `turboframe.ui.keymap`

Source: [turboframe/ui/keymap.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/ui/keymap.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

Options > Keys: the commands of `COMMAND_DEFS` and their keys, changed by the user (#17).

Each line is a command's title, its key in force and its name; typing filters. Enter (or Change) asks for the new key, which is pressed, not typed: Esc gives up. A key the menu bar keeps, or another command has, is refused and the dialog says whose it is. Remove takes a command's key away, Default gives it its own back. OK puts the keys in force (`set_command_keys`), Cancel leaves them as they were.

From a worker:

```python
overrides = await edit_keys(app)      # None: cancelled
if overrides is not None:
    settings.set("keys", overrides)   # what differs from COMMAND_DEFS, by name
```

At the next start the application gives them back: `app.set_command_keys(settings.values.keys)`.

## Contents

[`CM_KEY_CHANGE`](#cm_key_change), [`CM_KEY_DEFAULT`](#cm_key_default), [`CM_KEY_REMOVE`](#cm_key_remove), [`KeyCaptureDialog`](#class-keycapturedialog), [`KeymapDialog`](#class-keymapdialog), [`edit_keys`](#edit_keys), [`key_overrides`](#key_overrides)

### `CM_KEY_CHANGE`

`10319`

### `CM_KEY_DEFAULT`

`10321`

### `CM_KEY_REMOVE`

`10320`

### class `KeyCaptureDialog`

```python
class KeyCaptureDialog(TVDialog)
KeyCaptureDialog(title: str, current: str)
```

Asks for one key, pressed: `key` after OK.


### class `KeymapDialog`

```python
class KeymapDialog(TVDialog)
KeymapDialog(app)
```

Every command of `app`'s `COMMAND_DEFS` and its key. `keys` (name to key) holds the keys chosen; after OK the application puts them in force (`edit_keys` does).

- **`lines() -> list[str]`**
- **`selected() -> CommandDef | None`**
- **`say(text: str) -> None`**
- **`problem(d: CommandDef, key: str) -> str | None`**: Why `d` cannot take `key` (None: it can).
- **`set_key(d: CommandDef, key: str) -> bool`**
- **`change() -> None`**

### `edit_keys`

```python
async def edit_keys(app) -> dict[str, str] | None
```

The keys dialog; OK puts the keys chosen in force and returns `key_overrides(app)` (to keep), Cancel None. Call from a worker.

### `key_overrides`

```python
def key_overrides(app) -> dict[str, str]
```

The keys in force that differ from `COMMAND_DEFS`, by command name: what an application keeps.
