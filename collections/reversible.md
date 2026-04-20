## `Reversible`

**Description:**

Represents capability of iteration backwards with `reversed(obj)`.

**Class name:** `Reversible`

**Inherited from another base class:**

Yes → `Iterable`

**Methods:**

Abstract methods that must implement:

- From base classes:

  - `__iter__(self) -> Iterator | Generator` → return an Iterator, or be a Generator itself

- From Its own:

  - `__reversed__(self) -> Iterator` → return an Iterator

**Usage:**

Typical built-ins like `list`, `tuple`, `dict`, `str` can be considered as a `Reversible`.

**Example:**

```python
from collections.abc import Iterator, Reversible

class RangeLike[T: int]:
    def __init__(
        self,
        start: T = 0,
        end: T | None = None,
    ):
        self.start = start
        self.end = end

    def __iter__(self) -> Iterator[T]:
        print("run iter")

        if not self.end:
            return iter(range(self.start))

        return iter(range(self.start, self.end))

    def __reversed__(self) -> Iterator[T]:
        print("run reversed")

        if not self.end:
            return iter(range(self.start - 1, -1, -1))

        return iter(range(self.end - 1, self.start -1, -1))

var = RangeLike(10, 20)

print(12 in var)
# run iter
# True

print(list(var))
# run iter
# [10, 11, 12, 13, 14, 15, 16, 17, 18, 19]

for i in var: print(i, end=" ")
# run iter
# 10 11 12 13 14 15 16 17 18 19

print(list(reversed(var)))
# run reversed
# [19, 18, 17, 16, 15, 14, 13, 12, 11, 10]

print(isinstance(r, Reversible))  # True

```
