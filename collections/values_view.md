**Class name:** `ValuesView`

**Description:**

Represents a dynamic view of a mapping’s `values`.

Live-updating: reflecting changes in the underlying mapping.

Acts like a collection(`list`, `tuple`, `set`, `dict`, `str`), custom containers, etc.

Unlike `KeysView` or `ItemsView`, `ValuesView` does not **have to** act like a `Set`, it could be any other type of collection, because values might repeat.

**Inherited from another base class:**

Yes → `MappingView`, `Collection`

**Methods:**

Provides:

- From base classes:
  - `__len__(self) -> int` → return a non-negative int

- From Its own:
  - `__contains__(self, item) -> bool` → return a bool
  - `__iter__(self) -> Iterator | Generator` → return an Iterator, or be a Generator itself

**Usage:**

Returned by `map_var.values()`.

Typical built-ins like `dict_var.values()` can be considered as a `ValuesView`.

**Example:**

```python
from collections.abc import ValuesView

var = {"Alice": 10, "Bob": 20, "Sarah": 20}

isinstance(var.values(), ValuesView)
# True

```
