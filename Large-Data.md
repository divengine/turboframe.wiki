# Large Data

Tables and trees fed by a data source a page at a time, for records that are too many to hold in a table's memory: a query that answers a million rows, a server that answers slowly.

| | |
|---|---|
| Use it for | records from a database, a file or a server; lists too long to load at once; trees whose branches are costly to read |
| Import | `from turboframe.ui.data import Column, DataSource, ListSource, Query, RecordTable, RecordTree, TreeSource` |
| Needs | nothing beyond TurboFrame (on `main`, after v0.6.0) |
| Example | [examples/data/data_desk.py](https://github.com/divengine/turboframe/blob/main/examples/data/data_desk.py) (a million orders and a tree of regions); the catalog has "A table fed a page at a time" |

![A million orders sorted by Qty, two marked, 200 loaded; the regions' tree with South and Cove opened](images/data.png)

The controls stay Textual's own: a `RecordTable` is a `DataTable`, a `RecordTree` a `Tree`. Everything Textual documents for them still holds; what TurboFrame adds is where the rows come from.

## A table from a source

```python
@dataclass(frozen=True)
class Order:
    id: int
    customer: str
    qty: int
    status: str

columns = [
    Column("id", "Order", width=8),
    Column("customer", "Customer", width=14),
    Column("qty", "Qty", width=5, editable=True, parse=int),
    Column("status", "Status", width=8, editable=True, parse=parse_status),
]
source = ListSource(orders, key="id")          # or a DataSource of your own
table = RecordTable(source, columns, page_size=200,
                    actions=[("Mark as ~s~hipped", CM_SHIP), ("~D~elete", CM_DELETE)])
```

- The first page loads when the table is mounted; the next one when the cursor or the scroll comes near the last row loaded. `RecordTable.Loaded` says how many of the total are in the table.
- A click on a header sorts by its column (again: the other way; the header shows ▲ or ▼). `table.sort_by("qty")`, `table.set_filter("text")` and `table.reload()` do it from code.
- A new query drops a load still running: a slow answer to an older filter never shows.
- The cursor stays on its record when the record comes within as many rows as were loaded before; otherwise it goes to the top (a sort never pulls a million rows to find it). `await table.go_to_key(key)` looks as far as needed.
- **Marks**: Space marks a record (`√`), by its key, so marks stay across sorts and filters. `table.marked` holds the keys, `table.marked_records()` the records loaded.
- **Editable cells**: F2 or Enter on a column with `editable=True` asks for its new value; `parse` turns the text into the value, and a `ValueError`'s message is shown and the question asked again. The source's `update` stores it.
- **Actions**: Alt+F10 or a right click opens the `actions` as a local menu; the choice comes as `RecordTable.Action(command, records)` with the marked records, or the one under the cursor.

```python
def on_record_table_action(self, message: RecordTable.Action) -> None:
    if message.command == CM_DELETE:
        delete(message.records)
        message.table.reload()
```

## A source of your own

A source answers four questions, all but `key` async so that a database or a server can answer:

```python
class OrdersInTheDatabase:
    async def count(self, query: Query) -> int: ...
    async def fetch(self, query: Query, offset: int, limit: int) -> list[Order]: ...
    def key(self, order: Order) -> int: return order.id
    async def update(self, order: Order, column: Column, value) -> Order: ...  # for editable cells
```

`Query` holds `filter` (the text typed), `sort` (a column's name, or None) and `descending`. `ListSource` is the one for records already in a list: it filters on the columns' text and sorts on their values (None last); call `source.changed()` when the list changes outside it.

## A tree whose branches come when opened

```python
class Regions:
    async def children(self, parent): ...      # None: the roots
    def label(self, record) -> str: ...
    def has_children(self, record) -> bool: ...

tree = RecordTree(Regions())
```

A node's children are asked for when it is first opened (it shows `...` meanwhile) and kept when it closes; `tree.reload_node(node)` asks again, dropping an answer still coming for it. `node.data` is the record.
