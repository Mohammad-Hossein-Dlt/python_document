**Class name:** `Collection`

**Description:**

Represents a regular items that:

- has a length,
- you can iterate it,
- you can ask `x in obj`.

**Inherited from another base class:**
Yes → `Sized`, `Iterable`, `Container`

**Methods:**

Abstract methods that must implement:

- From base classes:

  - `__contains__(self, value) -> bool` → return a bool

  - `__len__(self) -> int` → return a non-negative int

  - `__iter__(self) -> Iterator | Generator` → return an Iterator, or be a Generator itself

**Usage:**

Typical built-ins like `list`, `tuple`, `set`, `dict`, `str` can be considered as `Collection`.

**Example:**

```python
from collections.abc import Collection, Generator

class Bag[T: list[str]]:

    def __init__(
        self,
        items: T = list[str](),
    ):
        self.items = list(items)

    def __contains__(self, x: object) -> bool:
        print("run contains")
        return x in self.items

    def __len__(self) -> int:
        print("run len")
        return len(self.items)

    def __iter__(self) -> Generator[T, None, None]:
        print("run iter")

        for i in self.items:
            yield i

var = Bag(["apple", "banana", "pear"])

print("pear" in var)
# run contains
# True

print(len(var))
# run len
# 3

print(list(var))
# run len
# run iter
# ['apple', 'banana', 'pear']

for i in var: print(i, end=" ")
# run iter
# apple banana pear

print(isinstance(var, Collection))
# True

```
