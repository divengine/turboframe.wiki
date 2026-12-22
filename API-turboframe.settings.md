# `turboframe.settings`

Source: [turboframe/settings.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/settings.py). Generated from the code of TurboFrame 0.7.0.dev0 by `tools/wiki_api.py`.

Typed settings in layers: the application's defaults, then each file it names, then what it sets while it runs (#17).

The application gives the schema (a dataclass, whose fields may be dataclasses too) and the layers (stores: `JsonStore` or anything with `load()` and `save(dict)`), lowest first. There is no global object: an application makes its `Settings` and passes it where it is needed.

:

```python
@dataclass
class Editor:
    tab_size: int = 4
    wrap: bool = False
```

```python
@dataclass
class MySettings:
    theme: str = "turbo-pascal"
    editor: Editor = field(default_factory=Editor)
    keys: dict[str, str] = field(default_factory=dict)
```

```python
settings = Settings(MySettings, [Layer("user", JsonStore("myapp")),
                                 Layer("project", JsonStore(...), writable=False)], version=2,
                    migrations={1: lambda data: {**data, "theme": data.pop("palette", "turbo-pascal")}})
settings.values.editor.tab_size     # 4, or what the user's file says, or the project's
settings.source("editor.tab_size")  # "default", "user", "project" or "runtime"
settings.set("editor.tab_size", 8)  # into the first writable layer (or layer="...")
settings.override(theme="cga")      # for this run only
```

- **Types**: a value of the wrong type (`"four"` for an int) is not taken; the layer below gives it, and
  `problems` says why. bool, int, float, str, Path, Enum, Literal, Optional, list, tuple, dict and dataclasses
  are understood.
- **Versions**: each layer's file keeps `settings_version`. An older file is migrated in memory, by
  `migrations[n]` (version n to n + 1, one after another), and written in the new form at the next `set`.
  A file of a newer version is read (the fields known) but never written.
- **Atomic**: `JsonStore` writes a temporary file and replaces the old one. A file shared with other
  components (histories, the colours) keeps their keys: a `set` reads the file again and changes only its
  field.
- **Corrupt files**: a layer's file that is not JSON, or not an object, is renamed `<name>.corrupt` (the
  user's settings are not lost) and read as empty; `problems` says so.

## Contents

[`VERSION_KEY`](#version_key), [`Layer`](#class-layer), [`Settings`](#class-settings), [`check`](#check)

### `VERSION_KEY`

`'settings_version'`

### class `Layer`

```python
class Layer
Layer(name: str, store: Any, writable: bool = True)
```

A level of settings: `store` has `load() -> dict` and `save(dict)`; `writable=False` is only read (a project's file in a repository, a system-wide file).


### class `Settings`

```python
class Settings(Generic)
Settings(schema: type[T], layers: Sequence[Layer] = (), *, version: int = 1, migrations: Mapping[int, Callable[[dict], dict]] | None = None)
```

The settings of schema `T` from its defaults and `layers` (lowest first), and runtime overrides on top (see the module's description).

- **`reload() -> T`**: Read every layer again.
- **`values`** (property): The settings in force, a `T`.
- **`get(name: str) -> Any`**: A setting by its dotted name (`"editor.tab_size"`).
- **`source(name: str) -> str`**: Where the value in force of `name` comes from: "runtime", a layer's name, or "default".
- **`layer_value(name: str, layer: str) -> Any`**: What `layer` says for `name` (KeyError: it says nothing).
- **`writable_layer(layer: str | None = None) -> Layer`**: The layer `set` writes to: `layer`, or the first writable one.
- **`set(name: str, value: Any, layer: str | None = None) -> None`**: Keep `value` for `name` in `layer` (the first writable one by default), at once. ValueError: the value is not of the setting's type (nothing is written). OSError: the file could not be written (the value is in force all the same).
- **`update(values: Mapping[str, Any], layer: str | None = None) -> None`**: Several settings at once, in one write.
- **`reset(name: str, layer: str | None = None) -> None`**: Take `name` out of `layer`: the layers below (or the default) give it again.
- **`override(**values: Any) -> None`**: Values for this run only (a command-line option, a test), above every layer. Dotted names are written with `__`: `override(editor__tab_size=2)`.
- **`clear_overrides() -> None`**

### `check`

```python
def check(value: Any, kind: Any) -> Any
```

`value` as type `kind` (from a JSON file: a Path from its text, an Enum from its value, a tuple from a list, a dataclass from an object); ValueError when it is not one.
