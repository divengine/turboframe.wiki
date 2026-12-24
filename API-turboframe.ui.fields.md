# `turboframe.ui.fields`

Source: [turboframe/ui/fields.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/ui/fields.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

Typed input lines and a calendar, with the Turbo Vision look (#14).

Each field is a textual-vision `InputLine` that knows its type: it accepts only the characters its type can hold, `value` reads the text as that type (`None` when the line is empty or wrong), `error` says what is wrong with it, and Up and Down change it by a step (Page Up and Page Down by a bigger one), as a spin box does.

- `NumberField`: a whole number (`int`), or a `Decimal` with `decimals` places; `minimum`,
  `maximum` and `step`. The mouse wheel turns it too.
- `DateField`: a `datetime.date` written as ISO 8601 (2026-12-22), whatever the language, so that what
  is typed means one date only; Up and Down change the day, Page Up and Page Down the month; Ctrl+Down or
  Alt+Down open the calendar.
- `TimeField`: a `datetime.time` (14:30, or 14:30:15 with `seconds`); Up and Down change the minute,
  Page Up and Page Down the hour, round the clock.
- `Calendar`: a month to choose a day from; `CalendarDialog` puts it in a dialog and `pick_date()`
  runs that dialog.

Textual has `MaskedInput` and `Input(type="integer")`; these are TurboFrame's because a Turbo Vision dialog is made of `InputLine`s, and because a form (`turboframe.ui.forms`) needs a typed value and its error from each control.

## Contents

[`Calendar`](#class-calendar), [`CalendarDialog`](#class-calendardialog), [`DateField`](#class-datefield), [`NumberField`](#class-numberfield), [`TimeField`](#class-timefield), [`TypedField`](#class-typedfield), [`pick_date`](#pick_date)

### class `Calendar`

```python
class Calendar(Widget, TVViewMixin)
Calendar(day: date | None = None, *, minimum: date | None = None, maximum: date | None = None, first_weekday: int = calendar.MONDAY, **kwargs: Any)
```

One month, to choose a day from. Arrows move the day, Page Up and Page Down the month, Ctrl+Page Up and Ctrl+Page Down the year, Home and End go to the month's first and last day; Enter, or a click on the chosen day, posts `Calendar.Chosen`. Weeks start on Monday (`first_weekday` changes it).

- **`allowed(day: date) -> bool`**
- **`go_to(day: date) -> None`**
- **`choose() -> None`**
- **`tv_handle_key(event: events.Key) -> bool`**
- **`day_at(x: int, y: int) -> date | None`**

### class `CalendarDialog`

```python
class CalendarDialog(TVDialog)
CalendarDialog(day: date | None = None, *, title: str = '', minimum: date | None = None, maximum: date | None = None)
```

A calendar with OK and Cancel; `value` holds the day after OK. Enter on the calendar is OK.

- **`valid(command: Command) -> bool`**

### class `DateField`

```python
class DateField(TypedField)
DateField(value: date | None = None, *, minimum: date | None = None, maximum: date | None = None, **kwargs: Any)
```

A date, written ISO 8601 (YYYY-MM-DD); Ctrl+Down or Alt+Down open the calendar.

- **`parse(text: str) -> date`**
- **`format(value: date) -> str`**
- **`clamp(day: date) -> date`**
- **`spin(steps: int) -> None`**
- **`tv_handle_key(event: events.Key) -> bool`**
- **`async pick() -> bool`**: Choose the date in the calendar; True if one was chosen.

### class `NumberField`

```python
class NumberField(TypedField)
NumberField(value: int | Decimal | None = None, *, minimum: int | Decimal | None = None, maximum: int | Decimal | None = None, step: int | Decimal = 1, decimals: int = 0, **kwargs: Any)
```

A number: `int` when `decimals` is 0, otherwise a `Decimal` with that many places.

- **`parse(text: str) -> int | Decimal`**
- **`format(value: int | Decimal) -> str`**
- **`clamp(value: int | Decimal) -> int | Decimal`**
- **`spin(steps: int) -> None`**

### class `TimeField`

```python
class TimeField(TypedField)
TimeField(value: time | None = None, *, seconds: bool = False, **kwargs: Any)
```

A time of day: HH:MM, or HH:MM:SS with `seconds`.

- **`parse(text: str) -> time`**
- **`format(value: time) -> str`**
- **`spin(steps: int) -> None`**

### class `TypedField`

```python
class TypedField(InputLine, Generic)
TypedField(value: T | None = None, *, max_len: int = 40, **kwargs: Any)
```

An input line that holds one value of a type. Subclasses define `parse`, `format` and `spin`.

- **`parse(text: str) -> T`**: The value `text` stands for; ValueError, with the message to show, when it stands for none.
- **`format(value: T) -> str`**
- **`spin(steps: int) -> None`**: Change the value by `steps` (negative: down).
- **`value`** (property): The value the line holds; None when it is empty or does not hold one (`error` says why).
- **`error`** (property): What is wrong with the text; None when it is empty or right.
- **`tv_handle_key(event: events.Key) -> bool`**

### `pick_date`

```python
async def pick_date(app, day: date | None = None, *, title: str = '', minimum: date | None = None, maximum: date | None = None) -> date | None
```

Run `CalendarDialog` and return the chosen day, or None. Call from a worker.
