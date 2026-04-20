## `Generator`

**Description:**

Represents an iterator that yields values lazily using yield, producing items on demand instead of storing them all in memory.

**Class name:** `Generator`

**Inherited from another base class:**
Yes → `Iterator`

**Methods:**
A `Generator` is a special kind of iterator created by `yield`.
It supports:

- ...

and also generator-specific methods:

- `send(value)`
- `throw(exc_type[, exc_val[, exc_tb]])`
- `close()`

**Usage:**

Represents coroutine-style generator objects returned by generator functions.

**Example:**

```python
from collections.abc import Generator

def counter() -> Generator[int, int, None]:
    n = 0
    while True:
        received = yield n
        n = received if received is not None else n + 1

gen = counter()

print(next(gen))          # 0
print(gen.send(10))       # 10
print(next(gen))          # 11

print(isinstance(gen, Generator))  # True
```
