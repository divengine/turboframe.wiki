# Packaging

## Depending on TurboFrame

TurboFrame is distributed from GitHub, not PyPI: its [Releases](https://github.com/divengine/turboframe/releases) carry the wheel, the sdist and their `SHA256SUMS`. Pin a release tag in your `pyproject.toml`:

```toml
[project]
dependencies = [
    "turboframe @ git+https://github.com/divengine/turboframe@v0.2.0",
]

[project.optional-dependencies]
dev = ["pytest>=8", "pytest-asyncio>=0.23"]
acceptance = ["turboframe[terminal] @ git+https://github.com/divengine/turboframe@v0.2.0"]
```

A direct reference (`@ git+...`) is allowed in your project's dependencies, but PyPI refuses packages that have one. To publish your application on PyPI, TurboFrame would have to be there too, which it is not. Distribute your application from GitHub, or as a binary.

Moving to a newer TurboFrame is a change of that tag, tested like any other change. Each release's notes list what changed and, before 1.0, how to migrate from an API change. A full commit SHA works the same way, to try a fix before it is released.

## What TurboFrame installs

- Textual 8.2 (`>=8.2,<9`) and textual-vision 0.0.1 (exactly: TurboFrame uses parts of it that may change);
- its Spanish catalogue (`turboframe/locale/es/LC_MESSAGES/turboframe.mo`), as package data;
- with `[terminal]`: tui-test 0.1.1 and psutil.

## A binary

Tools that freeze an application, such as PyInstaller, must keep the data files and the modules that are imported dynamically: TurboFrame's catalogue (otherwise its texts fall back to English), Textual's and textual-vision's CSS, and Pygments' lexers. The applications TurboFrame comes from build theirs like this:

```bash
pyinstaller --collect-all turboframe --collect-all textual --collect-all textual_vision \
            --collect-submodules pygments --name myapp src/myapp/__main__.py
```

In a `.spec` file, the same is `collect_all(package)` for each of the three, and `collect_submodules("pygments")`.

Check the binary in a real terminal (see [[Testing]]): start it, open a dialog, switch the language, exit.

## Licence

TurboFrame is under the GPL-3.0-or-later. An application that includes it, as a dependency or in a binary, and is distributed, is distributed under GPL-compatible terms. See [docs/licensing.md](https://github.com/divengine/turboframe/blob/main/docs/licensing.md).
