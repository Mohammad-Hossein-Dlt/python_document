**Class name:** `MutableMapping`

**Description:**

Represents a `key: value` view of a **mutable(read-only) changeable ordered(preserve insertion order)** collection.

**Inherited from another base class:**

Yes → `Mapping`

**Methods:**

Abstract methods you must implement:

- From base classes:
  - `__len__(self) -> int` → return a non-negative int
  - `__iter__(self) -> Iterator | Generator` → should iterate over keys | return an Iterator, or be a Generator itself
  - `__getitem__(self, key) -> Any` → return Any or raises IndexError

- From Its own:
  - `__setitem__(self, key, value) -> None` → return None
  - `__delitem__(self, key) -> None` → return None

From mixins, `MutableMapping` will _automatically_ give you things like:

- `clear(self) -> None` → return None
- `pop(self, key, default) -> Any` → return Any
- `popitem(self) -> tuple` → return tuple
- `setdefault(self, key, default) -> Any | None` → return Any or None
- `update(self, other) -> None` → return None

**Usage:**

A writable dict-like object.

Typical built-ins like `dict` can be considered as a `MutableMapping`.

**Example:**

```python
from collections.abc import Generator, MutableMapping
from typing import Any

class EnvView(MutableMapping):

    def __init__(
        self,
        pairs: dict = dict(),
    ):
        self.pairs = dict(pairs)

    def __contains__(self, x: object) -> bool:
        print("run contains")
        return x in self.pairs

    def __len__(self) -> int:
        print("run len")
        return len(self.pairs)

    def __iter__(self) -> Generator[Any, None, None]:
        print("run iter")

        for i in self.pairs:
            yield i

    def __getitem__(self, key) -> Any:
        print("run getitem")
        return self.pairs[key]

    def __setitem__(self, key, value) -> None:
        print("run setitem")
        self.pairs[key] = value

    def __delitem__(self, key) -> None:
        print("run delitem")
        del self.pairs[key]

var = EnvView({"USER": "alice", "SHELL": "/bin/bash"})

print("USER" in var)
# run contains
# True

print(len(var))
# run len
# 2

print(dict(var))
# run iter
# run getitem
# run getitem
# {'USER': 'alice', 'SHELL': '/bin/bash'}

for i in var: print(i , "→", var[i])
# run iter
# run getitem
# USER → alice
# run getitem
# SHELL → /bin/bash

print(var["USER"])
# run getitem
# alice

isinstance(var, MutableMapping)
# True

```
