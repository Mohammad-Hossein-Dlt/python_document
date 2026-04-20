**Class name:** `Mapping`

**Description:**

Represents a `key: value` view of an **immutable(read-only) ordered(preserve insertion order)** collection.

**Inherited from another base class:**
Yes → `Collection`

**Methods:**

Abstract methods you must implement:

- From base classes:
  - `__len__(self) -> int` → return a non-negative int
  - `__iter__(self) -> Iterator | Generator` should iterate over keys → return an Iterator, or be a Generator itself

- From Its own:
  - `__getitem__(self, key) -> Any` → return Any or raises IndexError

From mixins, `Mapping` will _automatically_ give you things like:

- `get(self, key, default=None) -> Any | None` → return Any or None
- `items(self) -> ItemsView` → return a ItemsView
- `keys(self) -> KeysView` → return a KeysView
- `values(self) -> ValuesView` → return a ValuesView
- `__contains__(self, key) -> bool` → checks keys, return a bool
- `__eq__(self, other: object) -> bool` / `a == b` → mapping equality to other, return a bool

**Usage:**

Typical built-ins like `dict` can be considered as a `Mapping`.

**Example:**

```python
from collections.abc import Generator, Mapping
from typing import Any

class EnvView(Mapping):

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

isinstance(var, Mapping)
# True

```
