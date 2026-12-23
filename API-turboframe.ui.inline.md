# `turboframe.ui.inline`

Source: [turboframe/ui/inline.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/ui/inline.py). Generated from the code of TurboFrame 0.7.0.dev0 by `tools/wiki_api.py`.

Small applications inline: under the shell's prompt, not over the whole screen, and back to it (#20).

The desktop takes the whole screen. A command-line tool often needs less: a bar while it works, a question, then its output where the user typed the command. Textual runs an app inline (`App.run(inline=True)`); this gives the patterns:

- `run_inline(app)`: runs `app` inline and returns its return value. What it drew stays in the terminal
  (`keep=False`: it is cleared). Textual has no inline mode on Windows: there the app takes the screen while
  it runs, and the terminal is as it was afterwards.
- `run_task_inline(title, job)`: `job(task)` (as for `ui.tasks`: `task.progress(0.5, "detail")`) under a
  line with the title, the bar, the time and what the job says; Esc or Ctrl+C cancels (its processes are
  killed). It returns the `Task`: `state` (`done`, `failed`, `cancelled`), `result`, `error`.
  `inline=False` runs it over the whole screen instead.

:

```python
task = run_task_inline("Download", download)
if task.state != "done":
    sys.exit(1)
print(f"{task.result} files")      # under the bar, in the terminal
```

## Contents

[`TaskApp`](#class-taskapp), [`run_inline`](#run_inline), [`run_task_inline`](#run_task_inline)

### class `TaskApp`

```python
class TaskApp(App)
TaskApp(title: str, job: Callable[[Task], Awaitable[Any]], *, width: int = 50)
```

One task in three lines: the title and what it says, the bar, the keys. It exits when the task ends, with the task as its return value.

- **`show() -> None`**
- **`action_cancel() -> None`**

### `run_inline`

```python
def run_inline(app: App, *, keep: bool = True) -> Any
```

Run `app` inline (over the whole screen on Windows) and return its return value.

### `run_task_inline`

```python
def run_task_inline(title: str, job: Callable[[Task], Awaitable[Any]], *, inline: bool = True, keep: bool = True) -> Task
```

`job(task)` under a bar, inline (`inline=False`: over the whole screen); the task once it ended.
