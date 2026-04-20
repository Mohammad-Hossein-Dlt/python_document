## `Container`

**Description:**

Represents `check membership` using the `in` operator.

**Class name:** `Container`

**Inherited from another base class:**
No

**Methods:**

Abstract methods that must implement:

- `__contains__(self, value) -> bool` → return a bool

**Usage:**

Any class that implements `__contains__`, is considered as a `Container`.

Typical built-ins like `list`, `tuple`, `set`, `dict`, `str` can be considered as a `Container`.

**Example:**

```python
from collections.abc import Container

class EvenNumbers[T: int]:

    def __init__(
        self,
        start: T | None = None,
        end: T | None = None,
    ):
        self.start = start
        self.end = end

    def __contains__(self, x: object) -> bool:
        print("run contains")

        if (self.start and self.start > x) or (self.end and self.end < x):
            return False

        return x % 2 == 0

var = EvenNumbers(start=10, end=20)

print(14 in var)
# run contains
# True

print(17 in var)
# run contains
# False

print(24 in var)
# run contains
# False

print(isinstance(var, Container))  # True
```
