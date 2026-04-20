**Class name:** `Sized`

**Description:**

Represents the capability of reporting size via `len()` method, allowing `len()` to be used.

**Inherited from another base class:**

No

**Methods:**

Abstract methods you must implement:

- From Its own:
  - `__len__(self) -> int` → return a non-negative integer

**Usage:**

Any object that implements `__len__` works: list, tuple, set, dict, str, custom containers, etc.

**Example:**

```python
from collections.abc import Iterable, Sized

class Bucket[T: Iterable]:

    def __init__(
        self,
        items: T = list(),
    ):
        self.items = items

    def __len__(self):
        print("run len")
        return len(self.items)

var = Bucket(["x", "y"])

print(len(b))
# 2

isinstance(b, Sized)
# True

```
