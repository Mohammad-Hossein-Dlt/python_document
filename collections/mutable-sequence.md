**Class name:** `MutableSequence`

**Description:**

Represents an **mutable(readable-writable) indexable changeable ordered(preserve insertion order)** collection.

**Inherited from another base class:**
Yes → `Sequence`

**Methods:**

Abstract methods you must implement:

- From base classes:

  - `__len__(self) -> int` → return a non-negative int

  - `__getitem__(self, index) -> Any` → return Any or raises IndexError

- From Its own:

  - `insert(self, index, value) -> None` → return None

  - `__setitem__(self, index, value) -> None` → return None

  - `__delitem__(self, index) -> None` → return None

From mixins, `MutableSequence` will _automatically_ give you things like:

- `append(self, value)`

- `clear(self)`

- `extend(self, iterable)`

- `reverse(self)`

- `pop(self, index)`

- `remove(self, value)`

- in-place operators:

- `__iand__(self, other: Iterable) -> Iterable` / `a &= b` → intersection `a` with `b`, called from left object `a`, return an Iterable

**Usage:**

Typical built-ins like `list` can be considered as a `MutableSequence`.

**Example:**

```python
from collections.abc import Iterable, Generator, MutableSequence

class MyList[T: Iterable](MutableSequence[T]):

    def __init__(
        self,
        iterable: T = [],
    ):
        self.items = list(iterable)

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

    def insert(self, i, value) -> None:
        print("run insert")
        self.items.insert(i, value)

    def __getitem__(self, i) -> T:
        print("run getitem")
        return self.items[i]

    def __setitem__(self, i, value) -> None:
        print("run setitem")
        self.items[i] = value

    def __delitem__(self, i) -> None:
        print("run delitem")
        del self.items[i]

var = MyList([1, 2, 3, 4, 5])

print(2 in var)
# run contains
# True

print(len(var))
# run len
# 5

print(list(var))
# run len
# run iter
# [1, 2, 3, 4, 5]

for i in var: print(i, end=" ")
# run iter
# 1 2 3 4 5

print(list(reversed(var)))
# run len
# run getitem
# run getitem
# run getitem
# run getitem
# run getitem
# [5, 4, 3, 2, 1]

print(var[2])
# run getitem
# 3

isinstance(ml, MutableSequence)
# True

```
