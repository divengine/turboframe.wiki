# LSP Helpers

`turboframe.lsp` has what an editor needs to speak with a language server, without any server or protocol library.

```python
from turboframe import lsp

line, column = lsp.to_position(text, offset)         # character offset -> (line, UTF-16 column)
offset = lsp.to_offset(text, line, column)           # and back
inserted = lsp.from_snippet("f(${1:a}, ${2:b})$0", "|")   # 'f(a, b)|': the snippet as text, | at $0
hover = lsp.clean_hover(lsp.plain_markup(contents))  # a hover's Markdown as plain text
```

The protocol counts columns in UTF-16 code units; Python counts characters. An emoji is one character and two units. `line_starts(text)` gives the offsets of each line, for many conversions on the same text.

## A session with a server

`turboframe.lsp.session` speaks to a language server on [pygls](https://github.com/openlawlibrary/pygls)'s client. It needs the `lsp` extra:

```bash
pip install "turboframe[lsp] @ git+https://github.com/divengine/turboframe@<tag>"
```

Describe your servers, find one, and subclass `LspSession` to name your application:

```python
from turboframe.lsp.session import LspSession, ServerSpec, diagnostics_in, find_command

PYRIGHT = ServerSpec("basedpyright", ("basedpyright-langserver", "--stdio"), language="python",
                     section="basedpyright", project_bins=(".venv/bin/basedpyright-langserver",))

class Session(LspSession):
    CLIENT_NAME = "myapp"          # what the server is told
    APP_NAME = "myapp"             # its temporary directories: ~/.cache/myapp/tmp

    def settings(self) -> dict:    # what the server asks for (workspace/configuration)
        return {"basedpyright": {"analysis": {"typeCheckingMode": "standard"}}}

command = find_command(PYRIGHT, root)            # the user's, the project's, then the PATH's
session = Session(PYRIGHT, command, root, on_diagnostics=show)
if not await session.start():
    notify(session.failed)                       # "basedpyright did not answer: <its last stderr line>"

session.open(path, text)                         # then change(), save(), close(), with the whole text
items, incomplete = await session.completion(path, offset)
hover = await session.hover(path, offset)
places = await session.definition(path, offset)  # Locations, columns in UTF-16: to_offset() them
uses = await session.references(path, offset)    # None when the server did not answer in time
await session.stop()
```

- Offsets are the editor's character offsets; the session converts them to the protocol's positions.
- Diagnostics come to `on_diagnostics(path, items)`; `diagnostics_in(text, items, source)` turns them into text ranges (errors and warnings, not hints), with `keep=` to drop what your language's idioms make a server misread.
- The server never prompts: its questions are answered as dismissed. Its own messages (errors, warnings) go to `on_message`, its progress to `on_progress`.
- It ends with your application. It runs in a process group of its own, tracked by `turboframe.process` (see [[Processes]]); a `stop()` while it is starting, or a cancelled `start()`, ends it too, its children included. Each server has a temporary directory of its own, removed when it stops.
- `prepare(temp)` runs before the server starts, to put files it should find in its temporary directory.

API: [[`turboframe.lsp.session`|API-turboframe.lsp.session]].

The completion list and the signature box an editor shows are in [[Completion]].

API: [[`turboframe.lsp`|API-turboframe.lsp]].
