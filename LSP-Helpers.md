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

A session with a server (pygls, starting the server, its messages) is not part of TurboFrame yet: see [[Roadmap]]. The completion list and the signature box are: see [[Completion]].

API: [[`turboframe.lsp`|API-turboframe.lsp]].
