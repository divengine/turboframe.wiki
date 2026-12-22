# Forms and Wizards

Typed input lines (numbers, dates, times), a calendar, forms made from a dataclass with their checks, a dialog that returns one, and wizards.

| | |
|---|---|
| Use it for | records to create and edit; settings with limits; anything asked of the user in a dialog with more than one line; a task done step by step |
| Import | `from turboframe.ui.fields import NumberField, DateField, TimeField, pick_date`, `from turboframe.ui.forms import form_field, prompt, Form, FormDialog, Wizard, FormStep, run_wizard` |
| Needs | nothing beyond TurboFrame (on `main`, after v0.6.0) |
| Example | [examples/forms/forms_desk.py](https://github.com/divengine/turboframe/blob/main/examples/forms/forms_desk.py); the catalog has "Numbers, dates and times", "A calendar", "A form dialog" and "A wizard"; the CRUD starter's dialog is a form |

![A booking's form dialog after OK: the price has three decimals, and the summary under the fields says so](images/forms.png)

## Typed input lines

Each one is a textual-vision `InputLine` that knows its type, so it sits in any Turbo Vision dialog: Tab, Enter and the hotkeys of its label work as for any line.

```python
copies = NumberField(1, minimum=1, maximum=99)                       # an int
price = NumberField(Decimal("9.95"), decimals=2, step=Decimal("0.05"))  # a Decimal with two places
day = DateField(date.today(), minimum=date.today())                  # written 2026-12-22 in every language
hour = TimeField(time(9, 30))                                        # 09:30; seconds=True for 09:30:00

copies.value      # 1, or None when the line is empty or wrong
copies.error      # None, or what is wrong: "At most 99", "Not a whole number"...
copies.value = 5  # writes the line
```

| Field | Keys | Refuses |
|---|---|---|
| `NumberField` | Up and Down by `step`, Page Up and Page Down by ten steps, the mouse wheel; never out of the range | letters; a fraction in a whole number; more places than `decimals` |
| `DateField` | Up and Down by a day, Page Up and Page Down by a month; Ctrl+Down or Alt+Down open the calendar | anything but digits and dashes; a day before `minimum` or after `maximum` |
| `TimeField` | Up and Down by a minute, Page Up and Page Down by an hour, round the clock | anything but digits and colons |

Up and Page Up add, Down and Page Down take away. A date is written ISO 8601 (year, month, day) whatever the language: "03/04" means two different days in two countries, "2026-04-03" one.

## The calendar

```python
chosen = await pick_date(app, date.today(), maximum=date(2027, 12, 31))   # in a worker: a date, or None
```

One month, weeks from Monday (`Calendar(first_weekday=calendar.SUNDAY)` changes that). Arrows move the day, Page Up and Page Down the month, Ctrl+Page Up and Ctrl+Page Down the year, Home and End the month's first and last day, Enter chooses; a click picks a day, a click on the chosen day chooses it, the wheel turns the months. Days out of the range are greyed and cannot be chosen. `Calendar` is a widget too, for a window of its own.

## Forms

A form is a dataclass. Each field becomes a labelled control chosen by its type; `form_field()` gives the label, the limits and the checks:

```python
@dataclass
class Booking:
    guest: str = form_field("~G~uest", required=True, width=30)
    nights: int = form_field("~N~ights", default=1, minimum=1, maximum=30)
    arrival: date = form_field("~A~rrival", default=date.today(), minimum=date.today())
    at: time = form_field("~T~ime", default=time(15, 0))
    room: Room = form_field("~R~oom", default=Room.DOUBLE, columns=3)        # an Enum: radio buttons
    breakfast: bool = form_field("~B~reakfast", default=True)                  # a check box
    price: Decimal = form_field("~P~rice a night", default=Decimal("80"), step=Decimal("5"))
    email: str = form_field("~E~mail", default="", validators=[lambda v: None if "@" in v else "Not an email"])
```

| The field's type | Its control |
|---|---|
| `str` | an input line (`password=True`, `max_len`) |
| `int`, `Decimal`, `float` | `NumberField` (`minimum`, `maximum`, `step`, `decimals`) |
| `date`, `time` | `DateField`, `TimeField` (`seconds`) |
| `bool` | a check box |
| an `Enum`, a `Literal[...]`, or any field with `choices=[(label, value), ...]` | radio buttons, in `columns` |
| `X \| None` | the same control; left empty, the field is None |

A field that is not optional needs a value; `required=True` also refuses an empty text. A field's `validators` are called with its value (never with an empty one) and return what is wrong, or None. Fields with `init=False` are left out.

Three checks, in this order, and all say what is wrong the same way:

1. each control: its type and limits, then the field's validators;
2. the dataclass itself: a `ValueError` raised by `__post_init__` (for example "An email or a phone, at least");
3. the form's `validate(instance)`: a check of the whole record, which returns a message, a list of them, or `{field: message}` to put the message on a field (a suite booked for one night: on Nights).

## A form in a dialog: prompt

```python
booking = await prompt(app, Booking, "New booking", validate=check_booking)        # in a worker
booking = await prompt(app, Booking, "Edit booking", current)                      # shows current first
if booking is not None:
    ...
```

`prompt` runs a `FormDialog`, sized to its fields, and returns the instance, or None when cancelled. OK with something wrong keeps the dialog open: the summary under the fields lists what is wrong, the wrong lines show it in their colour, and the first wrong control gets the focus. Enter in a control is OK.

For a form in a window, or a dialog of your own, use the widget: `Form(Booking, value)` composes the controls and the summary; `form.read()` returns the instance or None, and `form.errors` says what is wrong (`{"nights": "At least 1"}`; the key `""` for the whole record); `form.write(value)` shows another one.

## Wizards

![The wizard's second step, shown because the guest comes for a company](images/forms-wizard.png)

```python
class CompanyStep(FormStep):
    def active(self, wizard) -> bool:                 # shown only when the guest comes for a company
        return wizard.steps[0].value.comes_for == "A company"

values = await run_wizard(app, "Register a guest", [
    FormStep("Guest", Guest, text="Who is coming."),
    CompanyStep("Company", Company),
    FormStep("Contact", Contact),
    SummaryStep(),
])                                                     # the values of the steps shown, or None
```

A wizard shows one step at a time under "Step 2 of 4: Company", with Back, Next (Finish on the last step) and Cancel. Next checks the step and stays on it when something is wrong; Back keeps everything typed, in every step; a step whose `active()` is false is skipped, and the count follows. Tab and the hotkeys reach only the step shown.

A `FormStep` is a step made of a form; its `value` is the instance. For anything else, subclass `WizardStep`: yield its widgets from `compose()`, check them in `check()` (False stays), fill them in `entered(wizard)` (called each time the step is shown, for a summary of the steps before it) and set `value`.

## Native, composed, deferred

- **Native:** Textual's `Input` (with `validators`), `MaskedInput`, `Select`, `SelectionList`, `RadioSet` and `Checkbox` are used as they are, in Textual's look; the catalog shows them. Use them in a screen of Textual widgets.
- **Composed by TurboFrame:** the typed lines, the calendar, forms, the form dialog and wizards, from textual-vision's `InputLine`, clusters and dialogs, so that they have the Turbo Vision look and the dialogs' keys.
- **Deferred:** three-state check boxes, sliders and ranges, until an application asks for one.
