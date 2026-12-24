# `turboframe.ui.forms`

Source: [turboframe/ui/forms.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/ui/forms.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

Typed forms over dataclasses, a form dialog that returns one, and wizards (#14).

A form is a dataclass: each field becomes a labelled control chosen by its type, and reading the form gives back an instance of the dataclass, or the list of what is wrong.

=====================================  ==========================================================
The field's type                       Its control
=====================================  ==========================================================
`str`                                an `InputLine` (`password`, `max_len`)
`int`, `Decimal`, `float`        `turboframe.ui.fields.NumberField` (`minimum`, `maximum`, `step`,
                                       `decimals`)
`datetime.date`, `datetime.time`   `DateField` (the calendar on Ctrl+Down), `TimeField` (`seconds`)
`bool`                               a check box
an `Enum`, a `Literal`             radio buttons; also any field given `choices`
`X | None`                           the same control; left empty, the field is None
=====================================  ==========================================================

`form_field()` gives a field its label (with a `~h~otkey`), its limits and its checks:

```python
@dataclass
class Contact:
    name: str = form_field("~N~ame", required=True)
    born: date | None = form_field("~B~orn", default=None, maximum=date.today())
    kind: Kind = form_field("~K~ind", default=Kind.PERSON)
```

- `Form(Contact, value)` is the widget: `read()` returns a `Contact` or None; `errors` then says what
  is wrong, field by field, the summary under the fields lists it and the first wrong control gets the focus.
  A field's `validators` check its value; the form's `validate` checks the whole instance; a ValueError
  raised by the dataclass's `__post_init__` is shown too.
- `FormDialog` puts a form in a dialog with OK and Cancel; `prompt(app, Contact, title)` runs it and
  returns the instance, or None when cancelled (Terminal.Gui's `Prompt<T>`).
- `Wizard` runs steps one after another in one dialog, with Back, Next (Finish on the last step) and Cancel:
  a step is checked before the next one opens, going back keeps what was typed, and a step can be skipped
  (`WizardStep.active`). `FormStep` is a step made of a form; `run_wizard()` returns the steps' values.

## Contents

[`CM_WIZARD_BACK`](#cm_wizard_back), [`CM_WIZARD_NEXT`](#cm_wizard_next), [`FieldSpec`](#class-fieldspec), [`Form`](#class-form), [`FormDialog`](#class-formdialog), [`FormStep`](#class-formstep), [`Wizard`](#class-wizard), [`WizardStep`](#class-wizardstep), [`form_field`](#form_field), [`prompt`](#prompt), [`run_wizard`](#run_wizard)

### `CM_WIZARD_BACK`

`10309`

### `CM_WIZARD_NEXT`

`10310`

### class `FieldSpec`

```python
class FieldSpec
FieldSpec(label: str = '', required: bool = False, validators: tuple[Validator, ...] = (), minimum: Any = None, maximum: Any = None, step: Any = None, decimals: int | None = None, choices: tuple[tuple[str, Any], ...] | None = None, columns: int = 1, password: bool = False, max_len: int = 255, seconds: bool = False, width: int | None = None)
```

What `form_field()` says about a field (kept in the dataclass field's metadata).


### class `Form`

```python
class Form(Vertical, Generic)
Form(model: type[T], value: T | None = None, *, validate: Callable[[T], 'str | Sequence[str] | dict[str, str] | None'] | None = None, id: str | None = None, classes: str | None = None)
```

The controls of a dataclass's fields, each with its label, and a summary of what is wrong.

- **`write(value: T) -> None`**: Show `value` in the controls.
- **`read() -> T | None`**: The instance the controls make, or None when something is wrong: `errors` says what, the summary lists it and the first wrong control gets the focus.

### class `FormDialog`

```python
class FormDialog(TVDialog, Generic)
FormDialog(title: str, model: type[T], value: T | None = None, *, validate: Callable[[T], Any] | None = None, ok_label: str = '', width: int | None = None)
```

A form in a dialog with OK and Cancel: `value` holds the instance after OK. OK stays in the dialog while something is wrong; Enter in a control presses OK.

- **`valid(command: Command) -> bool`**

### class `FormStep`

```python
class FormStep(WizardStep, Generic)
FormStep(title: str, model: type[T], value: T | None = None, *, text: str = '', validate: Callable[[T], Any] | None = None)
```

A step made of a form: `value` is the dataclass instance once the step is passed.

- **`check() -> bool`**

### class `Wizard`

```python
class Wizard(TVDialog)
Wizard(title: str, steps: Sequence[WizardStep], *, width: int | None = None, height: int | None = None)
```

Steps one after another, with Back, Next (Finish on the last step) and Cancel. The wizard ends with `Command.OK` once the last step is checked; `values` then holds each shown step's value.

- **`values`** (property): The value of each step shown, in order.
- **`go(index: int) -> None`**: Show step `index`.
- **`next() -> bool`**: Check the step and go on, or finish on the last one; False when the step is not right.
- **`back() -> bool`**
- **`valid(command: Command) -> bool`**

### class `WizardStep`

```python
class WizardStep
WizardStep(title: str, *, text: str = '')
```

One step of a wizard. Subclasses yield the step's widgets from `compose()` and may check them in `check()` (False stays on the step); `value` is what the step gives the wizard's result.

- **`check() -> bool`**
- **`active(wizard: 'Wizard') -> bool`**: Whether the step is shown, given what the steps before it hold (`wizard.steps`).
- **`entered(wizard: 'Wizard') -> None`**: The step has just been shown.

### `form_field`

```python
def form_field(label: str = '', *, default: Any = <dataclasses._MISSING_TYPE object>, default_factory: Any = <dataclasses._MISSING_TYPE object>, required: bool = False, validators: Iterable[Validator] = (), minimum: Any = None, maximum: Any = None, step: Any = None, decimals: int | None = None, choices: Iterable[tuple[str, Any]] | None = None, columns: int = 1, password: bool = False, max_len: int = 255, seconds: bool = False, width: int | None = None) -> Any
```

A dataclass field with what its form control needs.

`required`: a text may not be empty, an optional value may not be None (fields whose type is not optional need a value anyway). `validators`: callables given the value (not None) that return what is wrong, or None. `choices`: (label, value) pairs shown as radio buttons, in `columns`. `width`: the control's width in cells.

### `prompt`

```python
async def prompt(app, model: type[T], title: str, value: T | None = None, *, validate: Callable[[T], Any] | None = None, ok_label: str = '') -> T | None
```

Ask for a `model` in a form dialog: the instance, or None when cancelled. Call from a worker.

### `run_wizard`

```python
async def run_wizard(app, title: str, steps: Sequence[WizardStep], **kwargs: Any) -> list[Any] | None
```

Run a wizard: the values of the steps shown, or None when cancelled. Call from a worker.
