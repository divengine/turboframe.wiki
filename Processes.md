# Processes

`turboframe.process` makes sure the processes your application starts die with it and never ask anything on its screen. Language servers, debuggers, scripts and git must not outlive the application, however it ends: its exit command, an error, Ctrl+C, a test that leaves, a kill.

| | |
|---|---|
| Use it for | every program your application starts: a build, a linter, git, a language server, a debugger |
| Import | `from turboframe import process` |
| Needs | nothing beyond TurboFrame; it imports nothing of Textual |
| Extend | `quiet_env()` for your environment; `group=True` for a program that starts others |

## Running a command

```python
from turboframe import process

result = await process.run(["python", "-m", "pytest", "-q"], cwd=project, on_line=output.append,
                           on_progress=status.set, timeout=600, env=process.quiet_env())
if not result.ok:
    print(result.code, result.output)
```

`run(argv, cwd=None, env=None, on_line=None, on_progress=None, stdin=None, timeout=None, group=False)` runs a command to its end:

- `on_line` gets its output line by line, both streams;
- `on_progress` gets the lines it rewrites in place (`Receiving objects: 45%`, ending in a lone `\r`);
- `stdin` is text to write to it; without it, the command reads nothing;
- `Result(code, output)` has `.ok` when the code is 0;
- it raises `OSError` when the command cannot start, and `TimeoutError` after `timeout` seconds. `TimeoutError` is an `OSError` too, so catch it first. Cancelling the task kills the process. In both cases the process has ended when the exception reaches you.
- `group=True`: on Linux the command leads a session of its own. It then has no terminal to ask on (ssh, git), and a timeout or a cancel kills everything it started.

`quiet_env()` is the environment with prompts and pagers off (`GIT_TERMINAL_PROMPT=0`, `GCM_INTERACTIVE=never`, `PAGER=cat`): give it to anything that might ask for a password.

## Long-running processes

```python
from asyncio.subprocess import PIPE

server = await process.start("pyright-langserver", "--stdio", stdin=PIPE, stdout=PIPE)
```

`start(*argv, group=False, **kwargs)` is `asyncio.create_subprocess_exec` with two guards. On Linux the kernel sends the process SIGTERM when your application dies, even when it is killed (`PR_SET_PDEATHSIG`). And the process is **tracked**, so `kill_all()`, which runs when the application closes and at exit, kills it if it still runs. `kill(p)` and `kill_group(p)` end one. `running()` lists those still alive.

## Closing

An application on Textual's loop does, when it mounts, `process.opening()`; and when it unmounts, `process.closing()`, `await process.settle()`, `process.kill_all()`. `DesktopApp` does both for you. `settle` exists for a CPython bug (gh-103847, in 3.11 and 3.12): the loop could not close while asyncio was starting a process.

`process` imports nothing of Textual: a command-line tool can use it.

## A command run to its end

`communicate(*argv, input=None, timeout=None, group=False, **kwargs)` runs a program with an input and waits for all of its output, at most `timeout` seconds. `kwargs` go to the process (`cwd`, `env`). It returns an `Output(code, out, err, timed_out)`: `out` and `err` are bytes, `text("out")` and `text("err")` decode them:

```python
from turboframe import process

done = await process.communicate("php", "-l", input=text.encode(), timeout=10)
if done.timed_out:
    ...                                  # killed and reaped
elif done.code != 0:
    show(done.text("err"))
```

Its standard input is empty unless you give one, so it never waits on a prompt. Out of time it is killed (its whole group with `group=True`) and reaped, and the `Output` has `timed_out=True` and empty `out` and `err`. Cancelled, from a progress box's Esc, it is killed and the cancel goes on. A program that is not there raises `OSError`, yours to word.

`command_line(argv)` shows a command as this system's shell would take it, and `split_arguments(text)` reads arguments typed on one line (Run > Parameters), quotes keeping spaces.

To show what a command prints, in a window that follows it, see [[Log and Output Windows]].

API: [[`turboframe.process`|API-turboframe.process]].
