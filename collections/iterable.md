**Class name:** `Iterable`

**Inherited from another base class:**
No

**Description:**

Represents something you can use operators like **loop**(`for i in x`), **check membership**(`if i in x`), or **convert them to a Collection**.

**Methods:**

Abstract methods that must implement:

- `__iter__(self) -> Iterator | Generator` → return an Iterator, or be a Generator itself

**Usage:**

Typical built-ins like `list`, `tuple`, `set`, `dict`, `str`, `generators`, `file objects`, etc can be considered as a `Iterable`.

**Example:**

```python
from collections.abc import Iterable, Generator

class CountToN[T: int]:

    def __init__(
        self,
        n: T = 0,
    ):
        self.n = n
        self.current_index = 0

    def __iter__(self) -> Generator[T, None, None]:
        print("run iter")

        self.current_index = 0
        while self.current_index != self.n:
            yield self.current_index
            self.current_index += 1

        self.current_index = 0

var = CountToN(10)

print(2 in var)
# run iter
# True

print(list(var))
# run iter
# [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

for i in var: print(i, end=" ")
# run iter
# 0 1 2 3 4 5 6 7 8 9

print(isinstance(var, Iterable))
# True
```
