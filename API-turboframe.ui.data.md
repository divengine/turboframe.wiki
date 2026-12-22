# `turboframe.ui.data`

Source: [turboframe/ui/data.py](https://github.com/divengine/turboframe/blob/main/src/turboframe/ui/data.py). Generated from the code of TurboFrame 0.7.0.dev0 by `tools/wiki_api.py`.

Records from a data source in Textual's `DataTable` and `Tree`, a page at a time (#16).

Textual's `DataTable` holds every row in memory and `Tree` every node: right for hundreds of rows, not for a query that answers millions. These adapters keep the controls as they are (a `RecordTable` is a `DataTable`, a `RecordTree` a `Tree`) and feed them from a source:

- `DataSource`: what a table asks for, all async so that a database, a file or a server can answer:
  `count(query)`, `fetch(query, offset, limit)`, `key(record)` (the record's stable identity) and, for
  editable cells, `update(record, column, value)`. `Query` holds the filter text and the sort.
  `ListSource` is one over records held in a list.
- `Column`: a column's title, how to read its value from a record (an attribute name or a function), how
  to show it, whether it sorts, and whether it is edited (with `parse`).
- `RecordTable`: loads the first page, and the next one when the cursor or the scroll comes near the
  last row loaded: the rows held are the rows seen. A new query (`set_filter`, `sort_by`, a click on a
  header, `reload`) cancels a load still running, whose answer is then dropped; the cursor stays on the
  same record when it comes within as many rows as were loaded (else it goes to the top). Space marks records (`marked`, by key); Enter or F2 on an editable
  cell asks for its new value; Alt+F10 or a right click opens a local menu of the application's `actions`.
- `TreeSource` and `RecordTree`: a tree whose children are asked for when a node is first expanded;
  collapsing and expanding again keeps them, `reload_node` asks again (and drops an answer still coming).

## Contents

[`Column`](#class-column), [`DataSource`](#class-datasource), [`ListSource`](#class-listsource), [`Query`](#class-query), [`RecordTable`](#class-recordtable), [`RecordTree`](#class-recordtree), [`TreeSource`](#class-treesource)

### class `Column`

```python
class Column(Generic)
Column(name: str, title: str = '', value: str | Callable[[R], Any] | None = None, show: Callable[[Any], str] | None = None, width: int | None = None, sortable: bool = True, editable: bool = False, parse: Callable[[str], Any] = <class 'str'>)
```

A column of a `RecordTable`.

`value`: an attribute name, or a function of the record (default: the attribute `name`). `show`: the value as text (default `str`; None shows as empty). `sortable`: a click on the header sorts by it. `editable`: Enter or F2 asks for a new value, which `parse` turns from text into the value (a ValueError's message is shown and the old value kept).

- **`read(record: R) -> Any`**
- **`text(record: R) -> str`**

### class `DataSource`

```python
class DataSource(Protocol)
DataSource(*args, **kwargs)
```

Where a `RecordTable` takes its records from.

- **`async count(query: Query) -> int`**: How many records the query answers.
- **`async fetch(query: Query, offset: int, limit: int) -> Sequence[R]`**: The records `offset` to `offset + limit` (fewer at the end) of the query, in its order.
- **`key(record: R) -> Hashable`**: The record's identity: the same record has the same key in every query.
- **`async update(record: R, column: Column[R], value: Any) -> R`**: Store `value` in the record's `column` and return the record as it is now (ValueError: refused, with the message to show).

### class `ListSource`

```python
class ListSource(Generic)
ListSource(records: Sequence[R], key: str | Callable[[R], Hashable] | None = None, columns: Sequence[Column[R]] = ())
```

A source over records held in a list. `key`: the identity (an attribute name or a function; default: the record itself). `columns`: what the filter looks into and what sorting reads (by default, the columns of the table that uses the source).

- **`key(record: R) -> Hashable`**
- **`changed() -> None`**: The records changed outside the source: the next query reads them again.
- **`async count(query: Query) -> int`**
- **`async fetch(query: Query, offset: int, limit: int) -> Sequence[R]`**
- **`async update(record: R, column: Column[R], value: Any) -> R`**

### class `Query`

```python
class Query
Query(filter: str = '', sort: str | None = None, descending: bool = False)
```

What a table asks its source for: the records whose text holds `filter` (as the source reads it), in the order of column `sort` (its name; None: the source's own order), `descending` or not.


### class `RecordTable`

```python
class RecordTable(DataTable, Generic)
RecordTable(source: DataSource[R], columns: Sequence[Column[R]], *, page_size: int = 200, marks: bool = True, actions: Sequence[tuple[str, int]] = (), id: str | None = None, classes: str | None = None)
```

A `DataTable` fed by a `DataSource`, a page at a time (see the module's description).

- **`records`** (property): The records loaded, in the table's order.
- **`reload(query: Query | None = None) -> None`**: Ask the source again (with `query`, or the one in force): a load still running is dropped.
- **`set_filter(text: str) -> None`**
- **`sort_by(column: str, descending: bool | None = None) -> None`**: Sort by `column`; again on the same column, the other way (unless `descending` says).
- **`async load_more() -> bool`**: Load the next page (False: everything is loaded, or another load runs).
- **`cursor_record() -> R | None`**
- **`cursor_key() -> Hashable | None`**
- **`index_of(key: Hashable) -> int`**: The row of the record with `key` among those loaded (-1: not loaded).
- **`async go_to_key(key: Hashable, reach: int | None = None) -> bool`**: The cursor on the record with `key`, loading pages until it comes, at most `reach` rows (None: all; False: not found).
- **`action_toggle_mark() -> None`**
- **`marked_records() -> list[R]`**: The marked records among those loaded, in the table's order.
- **`action_edit_cell() -> None`**
- **`replace_record(record: R) -> None`**: Show `record` again in its row (found by its key), as it is now.
- **`action_actions() -> None`**

### class `RecordTree`

```python
class RecordTree(Tree, Generic)
RecordTree(source: TreeSource[R], label: str = '', *, id: str | None = None, classes: str | None = None)
```

A `Tree` whose children come from a `TreeSource` when a node is first expanded. `node.data` is the record. A node shows "..." while its children come.

- **`reload_node(node: TreeNode) -> None`**: Ask for `node`'s children again (an answer still coming for it is dropped).
- **`loaded(node: TreeNode) -> bool`**

### class `TreeSource`

```python
class TreeSource(Protocol)
TreeSource(*args, **kwargs)
```

Where a `RecordTree` takes its nodes from.

- **`async children(parent: R | None) -> Sequence[R]`**: The children of `parent` (None: the tree's roots).
- **`label(record: R) -> str`**: The node's text.
- **`has_children(record: R) -> bool`**: Whether the node can be expanded (its children are asked for when it is).
