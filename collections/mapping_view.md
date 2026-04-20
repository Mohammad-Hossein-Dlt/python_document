**Class name:** `MappingView`

**Description:**

Represents a dynamic view over a mapping’s `keys`, `values`, or `items`.

Live-updating: reflecting changes in the underlying mapping.

**Inherited from another base class:**

Yes → `Collection`

**Methods:**

Provides:

- From base classes:
  - `__len__(self) -> int` → return a non-negative int

**Usage:**

`MappingView` is the common base for the objects returned by `dict.keys()`, `dict.items()`, `dict.values()`.

**Example:**

```python
from collections.abc import MappingView

var = {"Alice": 10, "Bob": 20, "Sarah": 20}

isinstance(var.items(), MappingView)
# True

isinstance(var.keys(), MappingView)
# True

isinstance(var.values(), MappingView)
# True

```
