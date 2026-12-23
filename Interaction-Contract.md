# Interaction Contract

What a TurboFrame application can promise the people who use it, and the checks that hold it to that.
TurboFrame gives most of it already. Your application keeps it by running the same checks in its tests,
or on itself while it runs.

The promises:

- it works with the keyboard alone, and with the mouse;
- it works in a terminal of any size;
- text in any script lines up;
- copy and paste work with or without a system clipboard;
- it reads in full colour, in 16 colours or with no colour;
- it works in each language it ships, on Linux and on Windows.

| | |
|---|---|
| Use it for | an application's tests (`assert contract.contract_problems(app) == []`), and a theme of your own |
| Import | `from turboframe.ui import contract`, `from turboframe.ui.themes import legibility_problems`, `from turboframe.text import cell_width, fit_cells` |
| Needs | nothing beyond TurboFrame (on `main`, after v0.6.1) |
| Example | [examples/quality/quality_desk.py](https://github.com/divengine/turboframe/blob/main/examples/quality/quality_desk.py); the catalog has "Text in cells" |
| Reference | [docs/interaction-contract.md](https://github.com/divengine/turboframe/blob/main/docs/interaction-contract.md): every rule, who gives it, the known gaps |

![The quality example checking itself: every rule holds, and where it runs](images/quality.png)

## The checks in your tests

```python
from turboframe.testing import wait_for
from turboframe.ui import contract, themes


async def test_my_app_keeps_the_contract():
    app = MyApp()
    async with app.run_test(size=(100, 30)) as pilot:
        await wait_for(pilot, lambda: app.desktop.current is not None, what="the first window")
        assert contract.contract_problems(app) == []
        assert await contract.resize_problems(pilot) == []


def test_my_themes():
    for name in ("my-theme", "my-dark-theme"):
        assert themes.legibility_problems(themes.get(name)) == []
```

Each check returns a list of problems, one line each, and an empty list when the rule holds.

| Check | What it finds |
|---|---|
| `keyboard_problems(app, elsewhere=())` | a command that no key, menu item or status line item reaches (pass in `elsewhere` the commands you reach another way, such as from a local menu); an entry of the menu bar without a hotkey; a hotkey twice in a menu; a key two commands share |
| `hotkey_problems(dialog_or_window)` | two controls with the same Alt+letter; a letter twice among a cluster's items |
| `mouse_problems(dialog_or_window)` | a control that takes clicks but is not in the Tab order and has no hotkey |
| `focus_problems(screen)` | nothing has the focus, or the focus is on something hidden |
| `resize_problems(pilot, sizes=((40, 12), (80, 24), (160, 50)))` | at each size: a window outside the desktop, a bar gone, the focus lost |
| `contract_problems(app)` | all of these but the resize, on the screen in front, and the theme in force |

Run the dialog checks in each language you ship: a translated label can take a letter another control
already has. TurboFrame does this for its own dialogs, in English and Spanish.

## The mouse and its keys

Everything the mouse does has a key: menus (F10, Alt+letter), buttons (Alt+letter, Tab, Enter for the
default one), lists (the arrows, Enter), windows (F6, Alt+number, Alt+0), the local menu (Alt+F10), the
status line (the key shown on each item). The one thing without a key is moving and sizing a window by its
frame, which belongs in textual-vision. Use Window > Tile and Cascade in the meantime.

## Text in cells

The screen counts in cells. A CJK character takes two cells, an accent that combines with its letter takes
none, and an emoji made of several joined with ZWJ is one. Never cut text with a slice: `text[:20]` can
split an accent from its letter and still overflow 20 cells.

```python
from turboframe.text import cell_width, fit_cells

cell_width("日本語")                   # 6
fit_cells(name, 20)                   # at most 20 cells, "..." at the end when cut
fit_cells(name, 20, pad=True)         # exactly 20 cells: the next column stays in place
fit_cells(name, 20, ellipsis="")      # cut without the dots
```

TurboFrame's file dialog and Git's blame cut names this way. See [[Glyphs]] for what your own strings may
contain.

## Few colours or none

Options > Colors chooses the colour depth: automatic, true colour, 256 or 16 colours.
`legibility_problems(theme)` checks three things:

- with 16 colours, no text becomes its background's colour;
- in greys, which is how Textual draws everything under `NO_COLOR`, texts keep a contrast of 3 or more;
- a selection never takes its window's background.

The theme editor runs this check and says when a change makes something hard to read.

Under `NO_COLOR` the desktop starts in `phosphor-white`, the theme made for greys. A theme passed to
`DesktopApp(palette=...)` or kept by Options > Colors still wins.

## The clipboard

`app.clipboard_route()`, from `ClipboardMixin` (see [[Viewers]]), says which way a copy goes:

| Route | Where | What a copy and a paste do |
|---|---|---|
| `system` | the computer's clipboard can be used: Windows, macOS, Wayland or X with their tools | copies reach other programs; pastes come from them |
| `terminal` | there is no clipboard tool, for example over SSH | copies are sent to the terminal (OSC 52), which may ignore them; a paste gives back what was last copied in the application |
| `browser` | the web modes | copies and pastes go through the browser |

Use it to tell the user why a paste from another program brought nothing.

## See also

- API: [`turboframe.ui.contract`](API-turboframe.ui.contract), [`turboframe.text`](API-turboframe.text), [`turboframe.ui.themes`](API-turboframe.ui.themes)
- [[Glyphs]], [[Themes and Colors]], [[Commands]], [[Testing]]
