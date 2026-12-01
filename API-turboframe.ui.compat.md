# `turboframe.ui.compat`

Source: [turboframe/ui/compat.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/ui/compat.py). Generated from the code by `tools/wiki_api.py`.

Terminal compatibility fixes for Textual's key parser.

Alt+letter must open a menu or reach a dialog's control. A terminal sends it as ESC followed by the letter, and Textual's parser (`textual._xterm_parser`) does two things with that which break the Turbo Vision model:

- `ESC f` and `ESC b` are in its table of sequences as iTerm's word moves
  (Ctrl+Right, Ctrl+Left), so Alt+F and Alt+B never arrive as Alt keys;
- `ESC 0` to `ESC 9` are in it as the characters macOS types with Option
  and a digit (`ESC 4` is `¢`), so Alt+1..9 never select a window;
- every Alt+letter key carries its letter as a character, so the focused input
  line types it before the menus see it.

These are **private Textual APIs**. The application applies it when its TUI starts, so a CLI or a core never touch them; `tests/test_compat.py` fails if a Textual upgrade makes it stop working.

## Contents

[`fix_alt_keys`](#fix_alt_keys)

### `fix_alt_keys`

```python
def fix_alt_keys() -> bool
```

Make Alt+letter arrive as `alt+<letter>` with no character. Returns True when applied now.
