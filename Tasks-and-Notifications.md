# Tasks and Notifications

Jobs that run in the background, a dialog to wait for one, the list of all of them, errors reported with their traceback, the notifications already gone, and small tools that run inline under the shell's prompt.

| | |
|---|---|
| Use it for | indexing, downloads, builds, imports: anything that takes a while and that the user may wait for, or leave running |
| Import | `from turboframe.ui.tasks import run_task, start_task, TaskListWindow, report_error`, `from turboframe.ui.notices import NoticesMixin, NoticesWindow`, `from turboframe.ui.inline import run_task_inline` |
| Needs | nothing beyond TurboFrame (on `main`, after v0.6.1) |
| Example | [examples/tasks/tasks_desk.py](https://github.com/divengine/turboframe/blob/main/examples/tasks/tasks_desk.py) and [examples/tasks/inline_tasks.py](https://github.com/divengine/turboframe/blob/main/examples/tasks/inline_tasks.py); the catalog has "A task to wait for" |

![Three tasks, a child process and a failure in the task list, and the task dialog of another](images/tasks.png)

## A task

```python
async def index(task):
    for n, path in enumerate(paths):
        task.progress(n / len(paths), path.name)
        await process.run(["indexer", str(path)])
    return len(paths)

task = start_task(app, "Index the project", index)   # in the background
task = await run_task(app, "Index the project", index)   # from a worker: under the task dialog
```

`job(task)` runs in a Textual worker. `task.progress(fraction, detail)` says how far it is (None: it cannot say) and `task.say(detail)` what it does. It ends in one of three states:

| `task.state` | What is kept | Notification |
|---|---|---|
| `done` | `task.result` | "Index the project: done" |
| `failed` | `task.error`, `task.details` (the traceback); the app goes on | an error |
| `cancelled` | | a warning |

`task.cancel()` stops it: the job gets `CancelledError` where it waits, so a `process.run` in progress kills its child. `await task.wait()` waits for the end; `notify=False` keeps it quiet.

**The task dialog** (`run_task`) shows what the job says, a bar and the time. Background (the default button) closes it and the job goes on, with a notification when it ends; Cancel stops it. It returns the task; a failure is reported with `report_error` first.

**The task list** (`TaskListWindow`) has every task of the app: a mark (`>` running, `+` done, `!` failed, `x` cancelled), the state, the bar, the time and what it says. Del cancels the one under the bar, Enter on a failed one shows its error, `clear()` forgets those that ended.

**When the app closes**, the tasks still running are cancelled and waited for (3 seconds at most): their `finally` blocks run, then the processes are killed as always ([[Processes]]).

## Errors

```python
await report_error(app, exc, title="Import")
```

An `ErrorDialog`: the message (`ValueError: the disk is full`), the traceback in a box that scrolls, and Copy, which puts both in the clipboard for a bug report.

## Notifications already gone

```python
class MyApp(NoticesMixin, DesktopApp): ...

app.insert_window(NoticesWindow())
```

Textual's `notify` shows a toast for a few seconds. `NoticesMixin` keeps each one (the last 200, in `app.notices`) and `NoticesWindow` lists them, the newest first, so the failure of a task in the background is still there after its toast went.

## Inline: under the prompt

```python
task = run_task_inline("Download", download)
if task.state != "done":
    sys.exit(1)
print(f"{task.result} files")
```

A command-line tool often needs a bar, not a desktop. `run_task_inline` runs the task under three lines (the title and what it says, the bar and the time, the keys) below the shell's prompt; Esc or Ctrl+C cancels it. What it drew stays, the tool prints after it, and the prompt comes back. `run_inline(app)` does the same for any Textual app. Textual has no inline mode on Windows: there the bar takes the screen while it runs, and what the tool prints after it is in the terminal as usual.

## See also

- API: [`turboframe.ui.tasks`](API-turboframe.ui.tasks), [`turboframe.ui.notices`](API-turboframe.ui.notices), [`turboframe.ui.inline`](API-turboframe.ui.inline)
- [[Progress]] (the progress box for one job), [[Processes]]
