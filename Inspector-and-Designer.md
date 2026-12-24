# Inspector and Designer

Two tools for the people who build TurboFrame applications. The **inspector** shows the widgets of a running
application: what each one is, where it is on the screen, and which one has the focus. The **form designer**
builds a form one field at a time, lets you try it at once, and writes it out as the Python you would have
written yourself.

| | |
|---|---|
| Use it for | finding out why a widget is hidden, has no focus or is the wrong size; starting a form without typing its dataclass |
| Import | `from turboframe.ui.inspector import open_inspector, inspect_text`, `from turboframe.ui.designer import FieldDraft, Kind, FormDesigner, dataclass_source` |
| Needs | nothing beyond TurboFrame (on `main`, after v0.7.0) |
| Example | [examples/designer/designer_desk.py](https://github.com/divengine/turboframe/blob/main/examples/designer/designer_desk.py); the catalog has "A form written out" |
| Reference | [docs/designer.md](https://github.com/divengine/turboframe/blob/main/docs/designer.md): what was built, where its edges are, and why there is no layout designer |

![The form designer beside the inspector, which points at the designer's list](images/designer.png)

## The inspector in any application

Set `TURBOFRAME_INSPECTOR=1` and press Ctrl+F12 in any TurboFrame application. You do not have to change the
application:

```bash
TURBOFRAME_INSPECTOR=1 python examples/desktop.py
```

The top half of the window lists the widgets of the screen in front, named as CSS selectors (`Button#ok.primary`).
A `*` marks the widget that has the focus, `~` the one under the mouse, and `(hidden)` a widget you cannot see.
The bottom half describes the widget under the bar:

- its type, id and classes;
- its region on the screen;
- whether it is shown, whether it can take the focus or has it, whether it is disabled;
- its Turbo Vision state and options;
- the styles its CSS sets;
- its CSS path.

That widget is tinted on the screen, so you can see which one it is.

| Key | What it does |
|---|---|
| F5 | read the tree again |
| Ctrl+F | go to the widget that had the focus before the inspector opened |
| Ctrl+C | copy the whole tree as text |

Without the variable there is no key and no window. The inspector only reads: the tint is the one change it
makes, and it goes away when the bar moves or the window closes.

From code, give it a menu item, or put the tree in a log or in a test that fails:

```python
from turboframe.ui.inspector import inspect_text, open_inspector, widget_tree

open_inspector(app)                     # the window, or the existing one brought to the front
print(inspect_text(app))                # every screen as indented lines
hidden = [n.label for n in widget_tree(app.screen) if n.hidden]
```

## The form designer

In TurboFrame a form is a dataclass ([[Forms and Wizards]]). The designer edits a list of fields. Each field has
a name, a type (text, integer, decimal, yes/no, date, time or choice), a label with its `~h~otkey`, whether it is
required, whether it may be left empty, a default and, for a choice, the choices.

| Key | What it does |
|---|---|
| Ins | add a field after the one under the bar |
| Enter | edit the field under the bar; the field dialog is itself a form |
| Del | remove the field |
| Ctrl+Up, Ctrl+Down | move the field |
| F9 | try the form, as your application would get it |
| F8 | show the Python source |
| Ctrl+R | rename the class |

The line under the list says whether the design is a form yet, and if not, why. It reports:

- a name that is not a Python name, or is used twice;
- a default its type cannot read;
- a choice without choices;
- a hotkey used twice (OK's `K` counts).

![The source the designer writes](images/designer-source.png)

The same functions work without the window:

```python
from turboframe.ui.designer import FieldDraft, Kind, build_model, dataclass_source, drafts_from_model

drafts = [FieldDraft("name", Kind.TEXT, "~N~ame", required=True),
          FieldDraft("born", Kind.DATE, "~B~orn"),
          FieldDraft("kind", Kind.CHOICE, "~P~erson or company", choices="person, company")]
print(dataclass_source("Contact", drafts))   # the module to keep in your project
Contact = build_model("Contact", drafts)     # the class itself, for a preview
drafts = drafts_from_model(Contact)          # and back, to change it
```

The designer never runs the code it writes. The preview class is made with `dataclasses.make_dataclass` from
names already checked, and the source is only text, saved where you choose. Once saved, the source belongs to
your application: edit it by hand like any other file. `drafts_from_model` reads it back for as long as it holds
only what the designer knows. It refuses anything else and names the field: an `Enum`, validators, or a `float`.

## What it does not do

- The inspector does not change styles or move widgets. It does not record messages or timings either;
  `textual console` does that.
- While a modal dialog is open you cannot use the inspector's window, but `inspect_text` still lists the
  dialog's screen.
- The designer does not lay out controls by hand. TurboFrame's forms size themselves from their fields and from
  their labels in the language in force, so a form keeps working when it is translated or when the terminal is
  small.
