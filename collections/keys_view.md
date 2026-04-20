**Class name:** `KeysView`

**Description:**

Represents a dynamic view of a mapping’s `keys`.

Live-updating: reflecting changes in the underlying mapping.

Acts like a `Set` (no duplicates).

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

Returned by `map_var.keys()`.

Good for **key** comparison between dicts.

Typical built-ins like `dict_var.keys()` can be considered as a `KeysView`.

**Example:**

```python
from collections.abc import KeysView

var_one = {"Alice": 10, "Bob": 20, "Sarah": 30}
var_two = {"Daniel": 40, "Sarah": 30, "Michael": 50}

var_one_keys = var_one.keys()
var_two_keys = var_two.keys()

print(var_one_keys & var_two_keys)
# {'Sarah'}

print(var_one_keys | var_two_keys)
# {'Alice', 'Bob', 'Sarah', 'Daniel', 'Michael'}

print(var_one_keys - var_two_keys)
# {'Alice', 'Bob'}

print(var_one_keys ^ var_two_keys)
# {'Alice', 'Bob', 'Daniel', 'Michael'}

isinstance(var_one_keys, KeysView)
# True

isinstance(var_two_keys, KeysView)
# True

```
