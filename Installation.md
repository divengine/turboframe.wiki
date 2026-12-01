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
pip install "turboframe @ git+https://github.com/divengine/turboframe@main"
```

`@main` installs the latest commit. For an application, pin a commit, so that every build gets the same code:

```bash
pip install "turboframe @ git+https://github.com/divengine/turboframe@<commit-sha>"
```

In your project's `pyproject.toml`:

```toml
[project]
dependencies = [
    "turboframe @ git+https://github.com/divengine/turboframe@<commit-sha>",
]
```

There are no released versions yet. When there are, a tag (`@v0.1.0`) works the same way.

## The real-terminal test extra

The plugin that tests your application in a real terminal (see [[Testing]]) needs two more packages, [tui-test](https://github.com/microsoft/tui-test) and [psutil](https://github.com/giampaolo/psutil). Install them with the `terminal` extra:

```bash
pip install "turboframe[terminal] @ git+https://github.com/divengine/turboframe@main"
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
