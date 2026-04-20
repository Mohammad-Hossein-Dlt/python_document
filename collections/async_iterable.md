**Class name:** `AsyncIterable`

**Inherited from another base class:**
No

**Description:**

Represents the capability of producing an asynchronous iterator via `__aiter__()`, enabling iteration with `async for`.

**Methods:**

Abstract methods that must implement:

-` __aiter__(self) -> AsyncIterator | AsyncGenerator` → return an AsyncIterator, or be a AsyncGenerator itself

**Usage:**

Typical built-ins like `list`, `tuple`, `set`, `dict`, `str`, `generators`, `file objects`, etc can be considered as a `AsyncIterable`.

**Example:**

```python
from collections.abc import Iterable, AsyncGenerator
import asyncio

class CountToN[T: int]:

    def __init__(
        self,
        n: T = 0,
    ):
        self.n = n
        self.current_number = 0

     # When __aiter__(self) -> AsyncGenerator

    async def __aiter__(self) -> AsyncGenerator[T, None, None]:
        print("run iter")

        self.current_number = 0
        while self.current_number < self.n:
            await asyncio.sleep(0.2)
            yield self.current_number
            self.current_number += 1

        self.current_number = 0

    # When __aiter__(self) -> AsyncIterator

    def __aiter__(self) -> AsyncIterator:
        print("run iter")
        self.current_number = 0
        return self.gen()

    async def gen(self):
        print("run gen")
        while self.current_number < self.n:
            await asyncio.sleep(0.2)
            next_number = self.current_number
            self.current_number += 1
            yield next_number

    # When __aiter__(self) -> Self | AsyncIterator

    def __aiter__(self) -> Self | AsyncIterator:
        print("run iter")
        self.current_number = 0
        return self

    async def __anext__(self):
        print("run next", end=" ")

        if not self.current_number < self.n:
            raise StopAsyncIteration

        await asyncio.sleep(0.2)
        next_number = self.current_number
        self.current_number += 1
        return next_number


var = CountToN(10)

async def main():

    # When __aiter__(self) -> AsyncGenerator
    async for i in var: print(i, end=" ")
    # run iter
    # 0 1 2 3 4 5 6 7 8 9

    # When __aiter__(self) -> AsyncIterator
    async for i in var: print(i, end=" ")
    # run iter
    # run gen
    # 0 1 2 3 4 5 6 7 8 9

    # When __aiter__(self) -> Self | AsyncIterator
    async for i in var: print(i)
    # run iter
    # run next 0
    # run next 1
    # run next 2
    # run next 3
    # run next 4
    # run next 5
    # run next 6
    # run next 7
    # run next 8
    # run next 9
    # run next, the last one reach StopIteration

    print(isinstance(var, AsyncIterable))
    # True

if __name__ == "__main__":
    asyncio.run(main())

```
