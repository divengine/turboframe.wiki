# Installation

TurboFrame is installed from GitHub. It is not published on PyPI.

## Requirements

- Python 3.11 or 3.12. Later versions are expected to work but are not tested in CI.
- Linux or Windows: see [[Platforms]].
- A terminal with a monospace font. Any modern terminal works: GNOME Terminal, Konsole, Windows Terminal, kitty, WezTerm, tmux.

TurboFrame installs its own dependencies: [Textual](https://github.com/Textualize/textual) 8.2, [textual-vision](https://github.com/karellen/textual-vision) 0.0.1 (pinned exactly, since TurboFrame uses parts of it that may change) and [Rich](https://github.com/Textualize/rich) 14.2 or later, which Textual needs too.

## Install

In a virtual environment:

```bash
python -m venv .venv
. .venv/bin/activate            # Windows: .venv\Scripts\activate
pip install "turboframe @ git+https://github.com/divengine/turboframe@v0.7.0"
```

A tag (`@v0.7.0`) always installs the same code. The [Releases](https://github.com/divengine/turboframe/releases) page lists every version, with its notes, its wheel, its sdist and their `SHA256SUMS`. You can install the wheel directly:

```bash
pip install "turboframe @ https://github.com/divengine/turboframe/releases/download/v0.7.0/turboframe-0.7.0-py3-none-any.whl"
```

To try a fix before it is released, pin a full commit SHA instead (`@<commit-sha>`); `@main` follows the latest commit and is for experiments only.

In your project's `pyproject.toml`:

```toml
[project]
dependencies = [
    "turboframe @ git+https://github.com/divengine/turboframe@v0.7.0",
]
```

## Optional extras

Some modules need one more package. Each is imported only by its own module, so an application installs only the extras it uses:

| Extra | Installs | For |
|---|---|---|
| `watch` | [watchdog](https://github.com/gorakhargosh/watchdog) `>=6,<8` | `turboframe.watch` and the explorer's folder watching (see [[Files]], [[The Explorer]]) |
| `lsp` | [pygls](https://github.com/openlawlibrary/pygls) `>=2.1,<3` | `turboframe.lsp.session` and `turboframe.ui.lsp`, the language server in the editor (see [[LSP Helpers]], [[The Editor]]) |
| `i18n` | [Babel](https://babel.pocoo.org/) `>=2.12` | `python -m turboframe.i18n_tools`, a development tool (see [[Translating Your Application]]) |
| `web` | [aiohttp](https://github.com/aio-libs/aiohttp) `>=3.9.5,<4` | `turboframe.web.server`: your application in a web browser with `--web` (see [[Web Mode]]); the launcher, `turboframe.web`, needs no extra |
| `console` | [pyavt](https://github.com/asciinema/avt) `0.1.2`; on Windows also [pywinpty](https://github.com/andfoy/pywinpty) `>=3.1,<4` | `turboframe.console` and `turboframe.ui.console`: a terminal in a window (see [[Console]]) |
| `terminal` | [tui-test](https://github.com/microsoft/tui-test) `0.1.1`, [psutil](https://github.com/giampaolo/psutil) `>=7` | `turboframe.testing.terminal`, the real-terminal tests (below) |

Everything else needs no extra: the desktop, the dialogs, the editor, the explorer (it then refreshes with Ctrl+R), the git windows (they need the `git` program), the command palette, the languages. The editor's syntax colours come from Textual's tree-sitter grammars: install `textual[syntax]` for them.

```bash
pip install "turboframe[watch,lsp] @ git+https://github.com/divengine/turboframe@v0.7.0"
pip install "turboframe[web] @ git+https://github.com/divengine/turboframe@v0.7.0"   # --web, the browser
pip install "turboframe[console] @ git+https://github.com/divengine/turboframe@v0.7.0"   # consoles
pip install "turboframe[hosted] @ git+https://github.com/divengine/turboframe@v0.7.0"   # --web-config, accounts
pip install "turboframe[charts] @ git+https://github.com/divengine/turboframe@v0.7.0"   # plots on axes
pip install "turboframe[images] @ git+https://github.com/divengine/turboframe@v0.7.0"   # image previews (Python 3.12 or later)
```

## The real-terminal test extra

The plugin that tests your application in a real terminal (see [[Testing]]) needs two more packages, [tui-test](https://github.com/microsoft/tui-test) and [psutil](https://github.com/giampaolo/psutil). Install them with the `terminal` extra:

```bash
pip install "turboframe[terminal] @ git+https://github.com/divengine/turboframe@v0.7.0"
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
