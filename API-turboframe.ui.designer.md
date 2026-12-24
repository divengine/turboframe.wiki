# `turboframe.ui.designer`

Source: [turboframe/ui/designer.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/ui/designer.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

The form designer: a form put together field by field, tried at once, and written out as Python (#21).

A form in TurboFrame is a dataclass (`ui.forms`). The designer edits a list of `FieldDraft` (a name, a kind, a label with its `~h~otkey`, whether it is required or may be left empty, a default, the choices) and turns it into the two things an application needs:

- `build_model(class_name, drafts)`: the dataclass itself, made with `dataclasses.make_dataclass`, for the
  preview (`prompt` runs it in the form dialog). Nothing is executed: no source is compiled or evaluated.
- `dataclass_source(class_name, drafts)`: the module an application keeps, with its imports and one
  `form_field` per field; it builds the same form.

`drafts_from_model(model)` reads a dataclass back into drafts (the kinds the designer knows), so an existing form can be changed. `design_problems(class_name, drafts)` lists what keeps a design from being a form: names that are not Python identifiers or are used twice, a default the kind cannot read, a choice without choices, a hotkey twice (or OK's `K`).

`FormDesigner` is the window: the fields in a list, Ins adds one, Enter edits the one under the bar (in a form dialog made from `FieldDraft`: the designer is a form too), Del removes it, Ctrl+Up and Ctrl+Down move it, F9 tries the form, F8 shows its source, Ctrl+R renames the class.

Laying controls out by hand (positions, sizes, several columns) is not designed here: a form's layout comes from its fields, as in the rest of TurboFrame (docs/designer.md says why).

## Contents

[`FieldDraft`](#class-fielddraft), [`FormDesigner`](#class-formdesigner), [`Kind`](#class-kind), [`SourceWindow`](#class-sourcewindow), [`build_model`](#build_model), [`dataclass_source`](#dataclass_source), [`design_problems`](#design_problems), [`drafts_from_model`](#drafts_from_model), [`parse_default`](#parse_default)

### class `FieldDraft`

```python
class FieldDraft
FieldDraft(name: str = '', kind: Kind = <Kind.TEXT: 'Text'>, label: str = '', required: bool = False, optional: bool = False, default: str = '', choices: str = '')
```

One field of a design; its form is the field dialog's.

- **`line(name_width: int = 16, label_width: int = 20) -> str`**: The draft as a line of the designer's list, in columns of these widths.

### class `FormDesigner`

```python
class FormDesigner(TVWindow)
FormDesigner(class_name: str = 'Form', drafts: list[FieldDraft] | None = None, *, title: str = '', number: int = 0)
```

A design's fields; the line under the list says whether it is a form yet.

- **`problems() -> list[str]`**
- **`model() -> type`**
- **`source() -> str`**
- **`at_bar() -> int`**
- **`show(keep: int | None = None) -> None`**: The list and the state line again; the bar on field `keep` (else where it was).
- **`add(draft: FieldDraft, at: int | None = None) -> None`**
- **`replace(index: int, draft: FieldDraft) -> None`**
- **`remove(index: int) -> None`**
- **`move(index: int, by: int) -> None`**
- **`action_add_field() -> None`**
- **`action_remove_field() -> None`**
- **`action_move(by: int) -> None`**
- **`action_preview() -> None`**
- **`action_show_source() -> None`**
- **`action_rename() -> None`**
- **`add_field() -> None`**
- **`edit_field() -> None`**
- **`rename() -> None`**
- **`preview() -> None`**
- **`show_source() -> SourceWindow | None`**: The source in a window of its own (one per designer), or the problems when it is not a form yet.

### class `Kind`

```python
class Kind(Enum)
```

What a field holds; each kind is one of `ui.forms`'s controls.


### class `SourceWindow`

```python
class SourceWindow(TVWindow)
SourceWindow(designer: FormDesigner)
```

A designer's source, as it is now: F5 reads it again, Ctrl+C copies it.

- **`show() -> None`**
- **`action_reread() -> None`**
- **`action_copy_source() -> None`**

### `build_model`

```python
def build_model(class_name: str, drafts: list[FieldDraft]) -> type
```

The dataclass the design describes; ValueError with the first problem when it is not a form.

### `dataclass_source`

```python
def dataclass_source(class_name: str, drafts: list[FieldDraft]) -> str
```

The design as a Python module: its imports and the dataclass, one `form_field` per field.

### `design_problems`

```python
def design_problems(class_name: str, drafts: list[FieldDraft]) -> list[str]
```

What keeps the design from being a form, one line each; empty when it is one.

### `drafts_from_model`

```python
def drafts_from_model(model: type) -> list[FieldDraft]
```

The fields of the dataclass `model` as drafts; ValueError for a field the designer cannot hold (an Enum, `choices` given to `form_field`, a validator, a type with no kind).

### `parse_default`

```python
def parse_default(draft: FieldDraft) -> Any
```

The draft's default as a value of its kind (MISSING when none was typed); ValueError when it cannot be read.
