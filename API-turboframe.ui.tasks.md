# `turboframe.ui.tasks`

Source: [turboframe/ui/tasks.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/ui/tasks.py). Generated from the code of TurboFrame 0.7.0.dev0 by `tools/wiki_api.py`.

Background tasks: started, followed, sent to the background, stopped, and their errors reported (#20).

Textual's workers run the work; the progress box (`ui.progress`) shows one job that the user waits for. This adds what an application with long jobs keeps writing again:

- `start_task(app, title, job)`: `job(task)` runs in a worker; it says how far it is with
  `task.progress(0.4, "file 4 of 10")` and may run processes (`turboframe.process`: a cancel kills them).
  The `Task` says its `state` (`running`, `done`, `failed`, `cancelled`), `result`, `error` and
  `details` (the traceback). When it ends, a notification says so (`notify=False`: nothing).
- `run_task(app, title, job)`: the same under a `TaskDialog`, with the bar, the time and two buttons:
  Background (the dialog closes, the task goes on, in the task list) and Cancel. It returns the task, once it
  ended or went to the background; a failure is reported with `report_error`.
- `TaskListWindow`: every task of the app, with its state, bar, time and what it says; Enter on one that failed
  reports its error, Del cancels the one under the bar, `clear()` forgets those that ended.
- `report_error(app, error, title=...)`: an `ErrorDialog` with the message, the details (a traceback) in a
  box that scrolls, and Copy.

When the app closes, Textual cancels the workers still running: each task ends `cancelled`, its `finally` blocks run, and the processes it started are killed with the app's (`process.kill_all`).

From a worker:

```python
async def index(task):
    for n, path in enumerate(paths):
        task.progress(n / len(paths), path.name)
        await process.run(["indexer", str(path)])
    return len(paths)
```

```python
task = await run_task(app, "Index the project", index)
if task.state == "done":
    app.notify(f"{task.result} files")
```

## Contents

[`CM_ERROR_COPY`](#cm_error_copy), [`CM_TASK_BACKGROUND`](#cm_task_background), [`STATES`](#states), [`ErrorDialog`](#class-errordialog), [`Task`](#class-task), [`TaskDialog`](#class-taskdialog), [`TaskListWindow`](#class-tasklistwindow), [`TaskManager`](#class-taskmanager), [`report_error`](#report_error), [`run_task`](#run_task), [`start_task`](#start_task), [`tasks_of`](#tasks_of)

### `CM_ERROR_COPY`

`10325`

### `CM_TASK_BACKGROUND`

`10324`

### `STATES`

`{'running': 'running', 'done': 'done', 'failed': 'failed', 'cancelled': 'cancelled'}`

### class `ErrorDialog`

```python
class ErrorDialog(TVDialog)
ErrorDialog(title: str, message: str, details: str = '')
```

An error: its message, the details (a traceback) in a box that scrolls, Copy and OK.


### class `Task`

```python
class Task
Task(manager: TaskManager, title: str, job: Callable[[Task], Awaitable[Any]], *, notify: bool = True)
```

One job and what it says. `job(task)` is called once, in a worker.

- **`progress(fraction: float | None, detail: str | None = None) -> None`**: How far the job is, 0 to 1 (None: it cannot say), and what it does now.
- **`say(detail: str) -> None`**: What the job does now.
- **`cancel() -> None`**: Stop it (its processes are killed): it ends `cancelled`.
- **`async wait() -> Task`**: Until it ended, whichever way.
- **`line() -> str`**: The task in one line of the task list.

### class `TaskDialog`

```python
class TaskDialog(TVDialog)
TaskDialog(task: Task, *, background: bool = True)
```

One task while the user waits for it: what it says, the bar, the time; Background and Cancel.

- **`show() -> None`**
- **`valid(command: Command) -> bool`**

### class `TaskListWindow`

```python
class TaskListWindow(TVWindow)
TaskListWindow(title: str = '', *, number: int = 0)
```

The app's tasks. Enter on one that failed: its error; Del: cancel the one under the bar.

- **`refresh_list() -> None`**
- **`chosen() -> Task | None`**
- **`action_cancel_task() -> None`**
- **`clear() -> None`**: Forget the tasks that ended.
- **`details() -> None`**

### class `TaskManager`

```python
class TaskManager
TaskManager(app)
```

The tasks of one app (`tasks_of(app)`).

- **`start(title: str, job: Callable[[Task], Awaitable[Any]], *, notify: bool = True) -> Task`**
- **`running() -> list[Task]`**
- **`clear() -> None`**: Forget the tasks that ended.
- **`cancel_all() -> None`**
- **`async shutdown(timeout: float = 3.0) -> bool`**: Cancel the tasks still running and wait (at most `timeout` seconds) until they ended: their `finally` blocks have run. DesktopApp does it when it closes. False: some did not end in time.
- **`changed(task: Task) -> None`**
- **`ended(task: Task) -> None`**

### `report_error`

```python
async def report_error(app, error: BaseException | str | None, *, title: str = '', details: str = '') -> None
```

Show `error` (an exception: its message, and its traceback as the details unless given).

### `run_task`

```python
async def run_task(app, title: str, job: Callable[[Task], Awaitable[Any]], *, background: bool = True) -> Task
```

`job(task)` under a `TaskDialog`; the task once it ended or went to the background (`running` still). A failure is reported (`report_error`) before it returns. Call from a worker.

### `start_task`

```python
def start_task(app, title: str, job: Callable[[Task], Awaitable[Any]], *, notify: bool = True) -> Task
```

Run `job(task)` in the background; the task list shows it.

### `tasks_of`

```python
def tasks_of(app) -> TaskManager
```

The app's tasks (made the first time they are asked for).
