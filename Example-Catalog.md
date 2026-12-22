# Example: the catalog

[examples/catalog](https://github.com/divengine/turboframe/tree/main/examples/catalog) shows what you can build with: Textual's and textual-vision's widgets, used as they are, and TurboFrame's components, made from them. Each scenario is a short function, and F4 shows its code, so you can copy what you see. It needs no extra.

```bash
python examples/catalog/catalog.py                     # in a terminal
python examples/catalog/catalog.py --web 127.0.0.1:9090  # or in a browser (the web extra)
```

![The catalog: the list filtered by typing, and textual-vision's controls](images/catalog.png)

| Key | Does |
|---|---|
| a letter, in Scenarios | filters the list (Backspace takes one back, Escape empties it) |
| Enter | opens the scenario under the bar, in the right half |
| F4 | the code of the scenario opened last |
| F3 | back to Scenarios |
| F6, Alt+number | the next window, or the one with that number |
| Options | another theme: every scenario in each |
| Alt+X | exit |

Each line says whose component it is, and the scenario's window says it again with what it does and which keys it takes:

- **[Textual]** and **[textual-vision]**: used as they are, with no wrapper. Import them from `textual.widgets` or `textual_vision`.
- **[TurboFrame]**: TurboFrame's own components.

The [capability matrix](https://github.com/divengine/turboframe/blob/main/docs/capability-matrix.md) explains the difference, and what is still missing.

![A scenario's code, in TurboFrame's editor](images/catalog-source.png)

## A scenario

A scenario is a function under `@scenario(...)` in `scenarios.py`: its title, category, whose component it is, what it shows and its keys. It yields the widgets of its window:

```python
@scenario("A data table", LISTS, TEXTUAL,
          "DataTable: columns, rows, a cursor; sorting is one call (sort()).",
          "Arrows move the cursor")
def data_table():
    table = tw.DataTable(id="table")
    table.add_columns("Release", "Date", "What")
    table.add_rows([...])
    yield table
```

Or it is an action on the application (`action=True`): a dialog or some windows, and what to say in the status line:

```python
@scenario("A question", DIALOGS, TURBOFRAME,
          "confirm() is a MessageBox with Yes and No; run_dialog() returns the command it ended with.",
          "Y or N; Escape cancels", action=True)
async def question(app) -> str:
    answer = await app.run_dialog(confirm("Delete", "Delete notes.md?"))
    return {Command.YES: "Yes", Command.NO: "No"}.get(answer, "Cancelled")
```

The catalog lists every function it finds under `@scenario`, and its test (`tests/test_catalog.py`) opens each one.

## The starters

[examples/starters](https://github.com/divengine/turboframe/tree/main/examples/starters) has three files to copy and grow:

| Starter | What it is | Code lines |
|---|---|---|
| `minimal.py` | a menu bar, a status line and one numbered window | 23 |
| `crud.py` | contacts in a list filtered by typing: Ins adds, Enter edits, Del deletes after a question, kept in a JSON file; its dialog is a form made from a dataclass ([[Forms and Wizards]]) | 87 |
| `inline.py` | a picker below the prompt, like fzf: type to filter, Enter prints the line | 43 |

Code lines leave out blank lines, comments and docstrings; `python tools/code_size.py` measures them. The inline picker is a Textual `App` run with `inline=True` that takes TurboFrame's filtered list and a theme, because the desktop needs the whole screen.
