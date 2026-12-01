# Files

`turboframe.files` opens, saves and lists a project's files. It needs no user interface, so a command-line tool or a service can use it too.

## Open and save without losing a byte

```python
from pathlib import Path
from turboframe.files import ChangedOnDisk, FileProblem, read_source, write_source

try:
    source = read_source(Path("models/book.py"))   # .text, .stamp
except FileProblem as problem:
    print(problem)            # why it was not opened, in TurboFrame's language

text = source.text + "# reviewed\n"
try:
    saved = write_source(source.path, text, expected=source.stamp)
except ChangedOnDisk:
    # another program changed the file since it was read: ask the user, then
    saved = write_source(source.path, text, expected=source.stamp, overwrite=True)
```

- `read_source` opens only UTF-8 text. A binary file, a file that is not UTF-8, or one over `MAX_BYTES` (5 MB) is refused with a reason, never decoded with replacements: saving it would rewrite bytes the user never changed. The text keeps its `\r\n` if the file has it.
- `write_source` writes a temporary file next to the target and then replaces it, so an interrupted save leaves the old file whole. The permissions are kept.
- The `Stamp` (modification time and size) is what the file was when it was read or saved. If the disk no longer matches, the save raises `ChangedOnDisk`, unless `overwrite=True` says the user chose to replace it. A new file has no stamp (`expected=None`); saving it is refused if a file of that name appeared meanwhile. `changed_on_disk(path, stamp)` asks the same question without saving.

## List and search

```python
from turboframe.files import project_files, read_text

for rel in project_files(Path("."), limit=20000):   # "src/app.py", with /
    text = read_text(Path(rel))                      # None for what is not text
```

`project_files` is git's list when the folder is a repository (what it tracks and what it does not ignore). Otherwise it walks the folder and skips `HIDDEN_NAMES` (version control, caches, virtual environments, `node_modules`), folders starting with a dot or ending with `.egg-info`, and compiled Python. Pass `hidden=` and `hidden_suffixes=` to change what a walk skips.

`read_text` is for searching, not editing: it returns None for a large, binary or unreadable file, replaces bytes that are not UTF-8, and makes every newline `\n`.

API: [[`turboframe.files`|API-turboframe.files]].
