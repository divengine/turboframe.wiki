# Platforms

| Platform | Status | In CI |
|---|---|---|
| **Linux** | supported | required: Python 3.11 and 3.12, the real-terminal tests |
| **Windows** | supported | required: Python 3.12, the real-terminal tests |
| macOS | not supported yet | a workflow that runs only by hand |

A pull request to TurboFrame is merged only when Linux and Windows pass.

## Linux

The reference platform. What only Linux has:

- a process your application started gets SIGTERM from the kernel when your application dies, even when it is killed (`PR_SET_PDEATHSIG`);
- `group=True` starts a process in a session of its own, so it has no terminal to ask on, and a timeout or a cancel ends its whole process group.

Any terminal with a monospace font works. Over SSH and in tmux, the terminal often does not say it can show true colour (`COLORTERM` is lost): choose the colour depth in Options > Colors, or pass `colors="truecolor"`. See [[Themes and Colors]].

## Windows

Windows Terminal is recommended; the old console works with 16 colours. A process your application started is tracked and killed when your application closes or exits, but not when it is killed outright: Windows has no equivalent of `PR_SET_PDEATHSIG` here. `group=True` has no effect.

## macOS

Not supported in this first stage. The code is portable, and both applications TurboFrame comes from have run on macOS, but it is not tested, and problems found there are not being fixed for now. On macOS, Option+digit types Alt+digit instead of its symbol (see [[The Desktop]]).

See also: [[Troubleshooting]].
