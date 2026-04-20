**Class name:** `ItemsView`

**Description:**

Represents a dynamic view of a mapping’s `(key, value)` pairs.

Live-updating: reflecting changes in the underlying mapping.

Acts like a `Set` of `key-value` pairs (no duplicates).

**Inherited from another base class:**

Yes → `MappingView`, `Set`

**Methods:**

Provides:

- From base classes:
  - `__len__(self) -> int` → return a non-negative int

- From Its own:
  - `__contains__(self, item) -> bool` → return a bool
  - `__iter__(self) -> Iterator | Generator` → return an Iterator, or be a Generator itself

  - set operators:
    - `__and__(self, other: Iterable) -> set` / `a & b` → intersection `a` with `b`, called from left object `a`, return a set
    - `__rand__(self, other: Iterable) -> set` / `a & b` → intersection `b` with `a`, called from right object `b`, return a

    - `__or__(self, other: Iterable) -> set` / `a | b` → union `a` with `b`, called from left object `a`, return a set
    - `__ror__(self, other: Iterable) -> set` / `a | b` → union `b` with `a`, called from right object `b`, return a

    - `__sub__(self, other: Iterable) -> set` / `a - b` → subtraction `a` with `b`, called from left object `a`, return a set
    - `__rsub__(self, other: Iterable) -> set` / `a - b` → subtraction `b` with `a`, called from right object `b`, return a

    - `__xor__(self, other: Iterable) -> set` / `a ^ b` → exclusive or (union - intersection) `a` with `b`, called from left object `a`, return a set
    - `__rxor__(self, other: Iterable) -> set` / `a ^ b` → exclusive or (union - intersection) `b` with `a`, called from right object `b`, return a set

**Usage:**

Returned by `map_var.items()`.

Good for **item**(`key-value` pairs) comparison between dicts.

Typical built-ins like `dict_var.items()` can be considered as a `ItemsView`.

**Example:**

```python
from collections.abc import ItemsView

var_one = {"Alice": 10, "Bob": 20, "Sarah": 30}
var_two = {"Daniel": 40, "Sarah": 30, "Michael": 50}

var_one_items = var_one.items()
var_two_items = var_two.items()

print(var_one_items & var_two_items)
# {('Sarah', 30)}

print(var_one_items | var_two_items)
# {('Alice', 10), ('Bob', 20), ('Sarah', 30), ('Daniel', 40), ('Michael', 50)}

print(var_one_items - var_two_items)
# {('Alice', 10), ('Bob', 20)}

print(var_one_items ^ var_two_items)
# {('Alice', 10), ('Bob', 20), ('Daniel', 40), ('Michael', 50)}

isinstance(var_one_items, ItemsView)
# True

isinstance(var_two_items, ItemsView)
# True

```
