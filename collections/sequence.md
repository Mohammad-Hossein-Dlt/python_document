**Class name:** `Sequence`

**Description:**

Represents an **immutable(read-only) indexable ordered(preserve insertion order)** collection.

**Inherited from another base class:**

Yes → `Collection`, `Reversible`

**Methods:**

Abstract methods that must implement:

- From base classes:

  - `__len__(self) -> int` → return a non-negative int

- From Its own:

  - `__getitem__(self, index) -> Any` → return Any or raises IndexError

From mixins, `Sequence` will _automatically_ give you things like:

- `index(self, value) -> int` → return a non-negative int

- `count(self, value) -> int` → return a non-negative int

- `__contains__(self, value) -> bool` → return a bool

- `__iter__(self) -> Iterator | Generator` → return an Iterator, or be a Generator itself

- `__reversed__(self) -> Iterator` → return an Iterator

**Usage:**

Typical built-ins like `list`, `tuple`, `str` can be considered as a `Sequence`.

**Example:**

```python
from collections.abc import Generator, Sequence

class FibSeq[T: int](Sequence[T]):

    def __init__(
        self,
        n: T,
    ):
        self.n = n
        self.current_index = 0

    def __contains__(self, x: object) -> bool:
        print("run contains")

        is_find = False

        while 0 <= self.current_index < self.n:
            a, b = 0, 1
            for _ in range(self.current_index):
                a, b = b, a + b

            self.current_index += 1
            if x == a:
                is_find = True

        self.current_index = 0
        return is_find

    def __len__(self) -> int:
        print("run len")
        return self.n

    def __iter__(self) -> Generator[T, None, None]:
        print("run iter")

        while 0 <= self.current_index < self.n:
            a, b = 0, 1
            for _ in range(self.current_index):
                a, b = b, a + b

            self.current_index += 1
            yield a

        self.current_index = 0

    def __getitem__(self, i) -> T:
        print("run getitem")

        if not 0 <= i < self.n:
            raise IndexError

        a, b = 0, 1
        for _ in range(i):
            a, b = b, a + b
        return a

var = FibSeq(10)

print(2 in var)
# run contains
# True

print(len(var))
# run len
# 10

print(list(var))
# run len
# run iter
# [0, 1, 1, 2, 3, 5, 8, 13, 21, 34]

for i in var: print(i, end=" ")
# run iter
# 0 1 1 2 3 5 8 13 21 34

print(list(reversed(var)))
# run len
# run getitem
# run getitem
# run getitem
# run getitem
# run getitem
# run getitem
# run getitem
# run getitem
# run getitem
# run getitem
# [34, 21, 13, 8, 5, 3, 2, 1, 1, 0]

print(var[8])
# run getitem
# 21

print(isinstance(var, Sequence))
# True
```
