# Histories

Turbo Vision's THistory: an input line remembers what was accepted in it. `HistoryInput(line, history_id)` (`turboframe.ui.history`) wraps an `InputLine` with a `▐↓▌` at its right. Down, or a click on it, opens the earlier entries, newest first. Type to filter them, Enter takes one, Esc closes.

![The Find line's history](images/history.png)

Each kind of line has its own history: `history_id` names it (`"find"`, `"replace"`, `"file"`, `"line"`...). TurboFrame's dialogs use these ids; yours choose their own. A dialog adds what its lines hold to their histories when it ends with anything but Cancel; outside a dialog, call `history_input.remember()`.

## Where they live

Histories live in a store, under its `"history"` key: any object with `load() -> dict` and `save(dict)`. Give it once, when your application starts:

```python
from turboframe.ui import history

history.set_store(settings)   # your settings module, or any object with load() and save()
```

Until then they live in memory (`MemoryStore`) for the session. Each history keeps its last 20 entries (`MAX_ENTRIES`).

`entries(history_id)` and `add(history_id, text)` read and write a history directly, for example for a command palette's recent commands.

`HistoryInput(line, history_id, offer=callable)` offers what the callable returns instead of the history, such as values from a file. What is offered is not remembered.

API: [[`turboframe.ui.history`|API-turboframe.ui.history]].

## A store for your settings

`turboframe.config.JsonStore("myapp")` is `~/.config/myapp/config.json` (`$XDG_CONFIG_HOME`; `%APPDATA%` on Windows unless `appdata=False`), and the store every component takes: `history.set_store(store)`, `DesktopApp.colors_store = store`, `DiffView.store = store`. It saves atomically, loads a broken file as `{}`, and `set_value(key, value)` says nothing on a read-only home.

API: [[`turboframe.config`|API-turboframe.config]].
