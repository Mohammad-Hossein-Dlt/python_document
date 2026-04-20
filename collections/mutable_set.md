**Class name:** `MutableSet`

**Description:**

Represents a mathematical set of unique elements (no duplicates) of an **mutable(readable-writable) changeable** collection.

**Inherited from another base class:**
Yes → `Set`

**Methods:**
Abstract methods you must implement:

- From base classes:
  - `__contains__(self, item) -> bool` → return a bool
  - `__len__(self) -> int` → return a non-negative int
  - `__iter__(self) -> Iterator | Generator` → return an Iterator, or be a Generator itself

- From Its own:
  - `add(self, element) -> None` → return None
  - `discard(self, element) -> None` → return None

From mixins, `MutableSet` will _automatically_ give you things like:

- `clear() -> None` → return None
- `pop() -> None` → return None
- `remove(elem) -> None` → return None (like discard but raises `KeyError` if missing)

- in-place operators:
  - `__iand__(self, other: AbstractSet) -> set` / `a &= b` → intersection `a` with `b`, called from left object `a`, return a set
  - `__ior__(self, other: AbstractSet) -> set` / `a |= b` → union `a` with `b`, called from left object `a`, return a set
  - `__isub__(self, other: AbstractSet) -> set` / `a -= b` → subtraction `a` with `b`, called from left object `a`, return a set
  - `__ixor__(self, other: AbstractSet) -> set` / `a ^= b` → exclusive or (union - intersection) `a` with `b`, called from left object `a`, return a set

**Usage:**

A writable set-like object.

Typical built-ins like `set` can be considered as a `MutableSet`.

**Example:**

```python
from collections.abc import Iterable, Generator, MutableSet

class MySet[T: Iterable](MutableSet[T]):

    def __init__(
        self,
        iterable: T = {},
    ):
        self.items = set(iterable)

    def __contains__(self, x) -> bool:
        print("run contains")
        return x in self.items

    def __len__(self) -> int:
        print("run len")
        return len(self.items)

    def __iter__(self) -> Generator[T, None, None]:
        print("run iter")

        for i in self.items:
            yield i

    def add(self, x) -> None:
        print("run add")
        self.items.add(x)

    def discard(self, x) -> None:
        print("run discard")
        self.items.discard(x)

var = MySet(["apple", "banana", "pear"])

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

var.add("orange")
# run add

print(list(var))
# run len
# run iter
# ['orange', 'apple', 'pear', 'banana']

var.discard("pear")
# run discard

print(list(var))
# run len
# run iter
# ['orange', 'apple', 'banana']

print(isinstance(var, MutableSet))
# True

```
