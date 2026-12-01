# Search

`turboframe.search` finds and replaces in plain text, with the options of Turbo Pascal's Find dialog. It knows nothing about widgets: use it on an editor's text, a file, a list.

```python
from turboframe.search import SearchError, SearchOptions, compile_pattern, find_wrapping, replace_all

options = SearchOptions(case_sensitive=False, whole_words=True, regex=False)
try:
    pattern = compile_pattern("total", options)
except SearchError as error:
    print(error)            # "Empty search text", "Bad regular expression: ..."
else:
    match, wrapped = find_wrapping(text, pattern, cursor)   # from the cursor, then from the top
    new_text, count = replace_all(text, pattern, "sum", options)
```

| | |
|---|---|
| `SearchOptions(case_sensitive=False, whole_words=False, regex=False, backward=False, entire_scope=False, prompt=True)` | what `SearchDialog` collects |
| `compile_pattern(text, options)` | a `re.Pattern`; `SearchError` with a message to show |
| `find(text, pattern, pos, backward=False)` | the next match from `pos`, or the previous one |
| `find_wrapping(text, pattern, pos, backward=False)` | the same, then from the other end: `(match, wrapped)` |
| `expand(match, replacement, options)` | the replacement for one match (`\1` only with `regex`) |
| `replace_all(text, pattern, replacement, options, start=0)` | `(new text, count)` |

Empty matches are skipped, so `a*` never loops. In literal mode, metacharacters in the text are not special and `\1` in the replacement is just text.

`SearchDialog` (see [[Dialogs]]) collects these options, and step 3 of the tutorial ([[Tutorial Dialogs]]) wires both to an editor.

API: [[`turboframe.search`|API-turboframe.search]].
