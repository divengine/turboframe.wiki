# `turboframe.console.local`

Source: [turboframe/console/local.py](https://github.com/divengine/turboframe/blob/v0.5.0/src/turboframe/console/local.py). Generated from the code of TurboFrame 0.5.0 by `tools/wiki_api.py`.

A local program on a pseudo-terminal, as a console's channel (docs/console.md, 4.1 and 4.1.1).

`open_local(argv)` starts `argv` (never parsed by a shell) on a pseudo-terminal of the size given and returns a `LocalChannel`, which follows the channel's rules of `console.channel`.

- **Linux**: a PTY from the standard library. The program is started with `os.posix_spawn(..., setsid=True)` and
  file actions that open the PTY's slave by its path, so it leads a new session with the PTY as its controlling
  terminal (a shell has job control) and no Python code runs in the child between fork and exec. A Python built
  against a glibc older than 2.26 (the ones uv installs) has no `setsid` there: `subprocess` starts
  `/bin/sh` in a new session, which opens the slave by its path and is replaced by the program (`exec`: the
  same process), with the same result. Either way, SIGPIPE and SIGXFSZ, which Python ignores, are
  at their default action in the program. The master is read only when `read()` is awaited, so the kernel's buffer
  is the backpressure. `close()` hangs up (SIGHUP to the foreground group, the master closed), waits
  `CLOSE_GRACE` for the program, then kills with SIGKILL every process still in its session.
- **Windows**: ConPTY through pywinpty (the `console` extra). The program is put in a job object that kills what
  is left in it when it closes; a reader thread fills a bounded queue. `close()` ends the program, then closes
  the job.

A process that deliberately leaves the session (`setsid`, daemons) or the job (a service, the Task Scheduler) is not reached: docs/console.md, 4.1.1, says what is promised and what is not.

Each channel is registered with `turboframe.process`, so `kill_all()` and the application's exit reach a console whose window was never closed.

## Contents

[`LocalChannel`](#class-localchannel), [`default_shell`](#default_shell), [`open_local`](#open_local)

### class `LocalChannel`

```python
class LocalChannel
LocalChannel()
```

A local program on a pseudo-terminal. Made by `open_local`.

- **`exit_status`** (property): The program's status once `close()` returned (a negative number: the signal that ended it).
- **`kill() -> None`**: End the program and what it left at once, without waiting (`turboframe.process.kill_all`).
- **`async close() -> None`**

### `default_shell`

```python
def default_shell() -> list[str]
```

The user's shell: `$SHELL` or `/bin/sh` on Linux, `%COMSPEC%` or `cmd.exe` on Windows.

### `open_local`

```python
async def open_local(argv: Sequence[str] | None = None, *, cwd: str | Path | None = None, env: Mapping[str, str] | None = None, cols: int = 80, rows: int = 24) -> LocalChannel
```

Start `argv` (`default_shell()` by default) on a pseudo-terminal of `cols` by `rows`. `turboframe.hosting.ProgramsNotAllowed` in a hosted session that may not run programs.
