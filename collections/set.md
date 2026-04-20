**Class name:** `Set`

**Description:**

Represents a mathematical set of unique elements (no duplicates) of an **immutable(read-only)** collection.

**Inherited from another base class:**
Yes → `Collection`

**Methods:**
Abstract methods you must implement:

- From base classes:
  - `__contains__(self, item) -> bool` → return a bool
  - `__len__(self) -> int` → return a non-negative int
  - `__iter__(self) -> Iterator | Generator` → return an Iterator, or be a Generator itself

From mixins, `Set` will _automatically_ give you things like:

- `isdisjoint(self, other) -> bool` → check empty intersection, return True if two sets have no intersection, return a bool
- `issubset(self, other) -> bool` → test whether every element in the right set is in the left set, return a bool
- `issuperset(self, other) -> bool` → test whether every element in the left set is in the right set, return a bool

- `intersection(self, *others: Iterable) -> set` → intersection with other, return a set
- `union(self, *others: Iterable) -> set` → union with other, return a set
- `difference(self, *others: Iterable) -> set` → subtraction with other, return a set
- `symmetric_difference(self, other: Iterable) -> set` → exclusive or (union - intersection) with other, return a set

- comparison operators:
  - `__lt__(self, other: AbstractSet) -> bool` / `a < b` less than other, return a bool
  - `__le__(self, other: AbstractSet) -> bool` / `a <= b` less than or equal to other, return a bool
  - `__gt__(self, other: AbstractSet) -> bool` / `a > b` greater than other, return a bool
  - `__ge__(self, other: AbstractSet) -> bool` / `a >= b` greater than or equal to other, return a bool
  - `__eq__(self, other: object) -> bool` / `a == b` → mapping equality to other, return a bool

- set operators:
  - `__and__(self, other: AbstractSet) -> set` / `a & b` → intersection `a` with `b`, called from left object `a`, return a set
  - `__or__(self, other: AbstractSet) -> set` / `a | b` → union `a` with `b`, called from left object `a`, return a set
  - `__sub__(self, other: AbstractSet) -> set` / `a - b` → subtraction `a` with `b`, called from left object `a`, return a set
  - `__xor__(self, other: AbstractSet) -> set` / `a ^ b` → exclusive or (union - intersection) `a` with `b`, called from left object `a`, return a set

**Usage:**

Typical built-ins like `frozenset` can be considered as a `Set`.

**Example:**

```python
from collections.abc import Iterable, Generator, Set

class FrozenBag[T: Iterable](Set[T]):

    def __init__(
        self,
        items: T = set[str](),
    ):
        self.items = set(items)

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

var = FrozenBag(["apple", "banana", "pear"])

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

print(isinstance(var, Set))
# True
```
