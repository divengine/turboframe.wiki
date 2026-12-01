# Installation

TurboFrame is installed from GitHub. It is not published on PyPI.

## Requirements

- Python 3.11 or 3.12. Later versions are expected to work but are not tested in CI.
- Linux or Windows: see [[Platforms]].
- A terminal with a monospace font. Any modern terminal works: GNOME Terminal, Konsole, Windows Terminal, kitty, WezTerm, tmux.

TurboFrame installs its own dependencies: [Textual](https://github.com/Textualize/textual) 8.2 and [textual-vision](https://github.com/karellen/textual-vision) 0.0.1 (pinned exactly, since TurboFrame uses parts of it that may change).

## Install

In a virtual environment:

```bash
python -m venv .venv
. .venv/bin/activate            # Windows: .venv\Scripts\activate
pip install "turboframe @ git+https://github.com/divengine/turboframe@v0.1.0"
```

A tag (`@v0.1.0`) always installs the same code. The [Releases](https://github.com/divengine/turboframe/releases) page lists every version, with its notes, its wheel, its sdist and their `SHA256SUMS`. You can install the wheel directly:

```bash
pip install "turboframe @ https://github.com/divengine/turboframe/releases/download/v0.1.0/turboframe-0.1.0-py3-none-any.whl"
```

To try a fix before it is released, pin a full commit SHA instead (`@<commit-sha>`); `@main` follows the latest commit and is for experiments only.

In your project's `pyproject.toml`:

```toml
[project]
dependencies = [
    "turboframe @ git+https://github.com/divengine/turboframe@v0.1.0",
]
```

## The real-terminal test extra

The plugin that tests your application in a real terminal (see [[Testing]]) needs two more packages, [tui-test](https://github.com/microsoft/tui-test) and [psutil](https://github.com/giampaolo/psutil). Install them with the `terminal` extra:

```bash
pip install "turboframe[terminal] @ git+https://github.com/divengine/turboframe@v0.1.0"
```

## Check it

```bash
python -c "import turboframe; print(turboframe.__version__)"
```

Then run the tutorial's first step from a clone of the repository:

```bash
git clone https://github.com/divengine/turboframe
cd turboframe
pip install -e .
python examples/tutorial/step1_hello.py
```

Alt+X exits. Next: [[Your First Application]].

## From a clone, to work on TurboFrame itself

```bash
git clone https://github.com/divengine/turboframe
cd turboframe
python -m venv .venv
.venv/bin/pip install -e ".[dev,terminal]"
.venv/bin/pytest                       # unit and component tests
.venv/bin/pytest acceptance/terminal   # in a real terminal
```
