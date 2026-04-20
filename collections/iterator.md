## `Iterator`

**Description:**

Represents:

- something you can use operators like **loop**(`for i in x`), **check membership**(`if i in x`), or **convert them to a Collection**.
- and the thing that produces values `once at a time`.

Iterators can be consumed only once. Any operation that iterates over them, such as **looping through them**(`for i in x`), **membership checks**(`if i in x`) or **converting them to a Collection** uses up their elements.
Because an iterator yields items one at a time and does not store them, it has none of the behaviors of typical collections, such as `list`.
For example it has no defined size and cannot be used with `len()`.
Membership checks also consume items up to the point of the match; if the item isn’t found, the entire iterator is exhausted and can’t be used again.

All iterators are iterables, but not all iterables are iterators.

**Class name:** `Iterator`

**Inherited from another base class:**
Yes → `Iterable`

**Methods:**

Abstract methods that must implement:

- From base classes:

  - `__iter__(self) -> Self | Iterator | Generator` → return Self or an Iterator, or be a Generator itself

- From Its own:

  - `__next__(self) -> Any` → return Any or raises `StopIteration`

**Usage:**

Typical built-ins like `generators`, `file objects`, etc can be considered as a `Iterator`.

**Example:**

```python
from collections.abc import Iterator
from typing import Self

class CountToN[T: int]:

    def __init__(
        self,
        n: T = 0,
    ):
        self.n = n
        self.current_index = 0

    def __iter__(self) -> Self:
        print("run iter")

        self.current_index = 0
        return self

    def __next__(self) -> T:
        print("run next")

        while self.current_index != self.n:
            next_number = self.current_index
            self.current_index += 1
            return next_number

        self.current_index = 0
        raise StopIteration

var = CountToN(10)

print(2 in var)
# run iter
# run next
# run next
# run next
# True

print(list(var))
# run iter
# run next
# run next
# run next
# run next
# run next
# run next
# run next
# run next
# run next
# run next
# run next, the last one reach StopIteration
# [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

for i in var: pass
# run iter
# run next
# run next
# run next
# run next
# run next
# run next
# run next
# run next
# run next
# run next
# run next, the last one reach StopIteration

print(isinstance(var, Iterator))
# True

```
