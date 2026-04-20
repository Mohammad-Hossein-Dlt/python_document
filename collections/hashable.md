**Class name:** `Hashable`

**Inherited from another base class:** No

**Description:**

The hash creates a fixed, short number for each **immutable** object so that Python can locate or compare that object very quickly.

It is used only on immutable objects so that the hash value always remains constant.

If a class implements a valid `__hash__` method and equality comparison (`__eq__`) that do not conflict, instances are considered _hashable_.

- **Notes**:
  - Always ensure that if `a == b`, then `hash(a) == hash(b)`.
    <br>
    For example, when defining a **key–value pair** in a dictionary (where the key is a **hashable object**) and performing a getitem operation using that same **hashable object**, both the `__eq__` method and the `__hash__` method must be implemented in such a way that they never conflict. It means the result of `__eq__` must always be **equal** to `__hash__`, and vice versa.

**Methods:**

- `__hash__(self)` → must return an integer hash value
- (optional) `__eq__(self, other)` → to ensure hash consistency

**Usage:**

1. Dictionaries: enabling high-speed lookup of a key’s value.

2. Sets: preventing duplicates and supporting fast searches.

3. Hash-table–based data structures: anywhere fast lookup is required.

A hash table is a table that places data in a specific location using a hash value, allowing the data to be found very quickly.

All immutable built-ins (`int`, `float`, `bool`, `str`, `tuple` of hashables, `frozenset`, etc.) are hashable.
Mutable types (`list`, `dict`, `set`) are **not** hashable.

**Example:**

```python
from collections.abc import Hashable

class Point:

    def __init__(self, x, y):
        self.x, self.y = x, y

    def __eq__(self, other):
        return isinstance(other, Point) and (self.x, self.y) == (other.x, other.y)

    def __hash__(self):
        return hash((self.x, self.y))

p1 = Point(1, 2)
p2 = Point(1, 2)

print(hash(p1), hash(p2))
# same hash

print(p1 == p2)
# True

print(isinstance(p1, Hashable))
# True

# can use as dict key or set element
d = {p1: "A"}
print(d[p2])
# 'A'
```
