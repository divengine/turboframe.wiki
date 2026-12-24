# `turboframe.ui.contract`

Source: [turboframe/ui/contract.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/ui/contract.py). Generated from the code of TurboFrame 0.8.0.dev0 by `tools/wiki_api.py`.

The interaction contract, as checks an application runs on itself (#22).

Each check returns a list of problems, one line each; an empty list means the contract holds. An application's test asserts it is empty (with Pilot, in a small terminal and a large one, in each language it ships), and a running application may show the list (`examples/quality` does). docs/interaction-contract.md says what each rule is for.

- `keyboard_problems(app)`: every command can be reached from the keyboard (its key, a menu item or a
  status line item), the menu bar's entries have hotkeys, no menu has a hotkey twice, and the commands' own
  checks (`CommandsMixin.command_problems`: keys used twice, keys Turbo Vision keeps) pass.
- `menu_problems(menu)`: a menu's entries without a hotkey (the bar's) and hotkeys used twice, submenus too.
- `hotkey_problems(root)`: in a dialog or a window, two controls with the same Alt+letter, or a cluster
  with an item's letter twice.
- `mouse_problems(root)`: a control that takes clicks but neither Tab nor a hotkey reaches.
- `focus_problems(screen)`: nothing has the focus where something can take it, or the focus is on a widget
  that cannot be seen.
- `resize_problems(pilot, sizes)`: at each size, a window outside the desktop, the bars gone, or the focus
  lost; the terminal's size is put back afterwards. Async: it lets the app lay itself out.
- `contract_problems(app)`: the checks that need no Pilot, on the screen in front: keyboard, hotkeys,
  mouse, focus, and the theme in force (`themes.legibility_problems`; its greys only under `NO_COLOR`).

## Contents

[`SIZES`](#sizes), [`contract_problems`](#contract_problems), [`focus_problems`](#focus_problems), [`hotkey_problems`](#hotkey_problems), [`keyboard_problems`](#keyboard_problems), [`menu_problems`](#menu_problems), [`mouse_problems`](#mouse_problems), [`resize_problems`](#resize_problems)

### `SIZES`

`((40, 12), (80, 24), (160, 50))`

### `contract_problems`

```python
def contract_problems(app, *, elsewhere: Iterable[int] = ()) -> list[str]
```

The checks without Pilot on the screen in front: the keyboard (`keyboard_problems`), the hotkeys and the mouse in the dialog or the window in front, the focus, and the theme in force (in greys too when the app runs under `NO_COLOR`).

### `focus_problems`

```python
def focus_problems(screen) -> list[str]
```

Nothing has the focus although a widget on `screen` can take it, or the focused widget is hidden or outside the screen.

### `hotkey_problems`

```python
def hotkey_problems(root: Widget) -> list[str]
```

In `root` (a dialog or a window): two shown controls with the same Alt+letter, and a cluster (check boxes, radio buttons) with an item's letter twice.

### `keyboard_problems`

```python
def keyboard_problems(app, *, elsewhere: Iterable[int] = ()) -> list[str]
```

What the keyboard cannot do in `app`: a command of its `COMMAND_DEFS` that no key, menu item or status line item reaches (`elsewhere`: commands reached another way, such as a local menu), the menu bar's problems (`menu_problems`) and the commands' own (`command_problems`).

### `menu_problems`

```python
def menu_problems(menu: Menu | None, *, path: str = '', bar: bool = True) -> list[str]
```

Hotkeys used twice among the entries of `menu` and of each submenu; on the bar (`bar`), an entry without one (Alt+letter is the only key that opens it directly).

### `mouse_problems`

```python
def mouse_problems(root: Widget) -> list[str]
```

In `root`: a shown, enabled control that takes clicks (a Turbo Vision view) but is not in the Tab order and has no hotkey, so only the mouse reaches it. Scroll bars are not counted: the keys of the view they belong to scroll it.

### `resize_problems`

```python
async def resize_problems(pilot, sizes: Sequence[tuple[int, int]] = ((40, 12), (80, 24), (160, 50))) -> list[str]
```

The terminal at each of `sizes` in turn (Pilot's `resize_terminal`): what `_layout_problems` finds there, once the app has laid itself out; the size there was is put back at the end.
