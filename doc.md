```python
from collections.abc import (
    Callable,
    Awaitable,
        Coroutine,

    Buffer,
    ByteString,

    Container,

    AsyncIterable,
        AsyncIterator,
            AsyncGenerator,

    Iterable,
        Iterator,
            Generator,

        Reversible,
        Collection,
            Sequence,
                MutableSequence,
            Set,
                MutableSet,
            Mapping,
                MutableMapping,

    Sized,
        MappingView,
            ItemsView,
            KeysView,
            ValuesView,

    Hashable,
)
```

### Quick inheritance map (summary)

- [`Container`](collections/container.md)

  <br>

- [`Iterable`](collections/iterable.md)
  <br>
  <br>
  - [`Iterator`](collections/iterator.md) → [`Iterable`](collections/iterable.md)
    - [`Generator`](collections/generator.md) → [`Iterator`](collections/iterator.md)
      <br>
      <br>

  - [`Reversible`](collections/reversible.md) → [`Iterable`](collections/iterable.md)
    <br>
    <br>
  - [`Collection`](collections/collection.md) → [`Container`](collections/container.md), [`Sized`](collections/sized.md), [`Iterable`](collections/iterable.md)
    <br>
    <br>
    - [`Sequence`](collections/sequence.md) → [`Collection`](collections/collection.md), [`Reversible`](collections/reversible.md)
      - [`MutableSequence`](collections/mutable-sequence.md) → [`Sequence`](collections/sequence.md)
        <br>
        <br>

    - [`Set (AbstractSet)`](collections/set.md) → [`Collection`](collections/collection.md)
      - [`MutableSet`](collections/mutable_set.md) → [`AbstractSet`](collections/set.md)
        <br>
        <br>

    - [`Mapping`](collections/mapping.md) → [`Collection`](collections/collection.md)
      - [`MutableMapping`](collections/mutable_mapping.md) → [`Mapping`](collections/mapping.md)

  <br>

- [`Sized`](collections/sized.md)
  <br>
  <br>
  - [`MappingView`](collections/mapping_view.md) → [`Sized`](collections/sized.md)
    <br>
    <br>
    - [`ItemsView`](collections/items_view.md) → [`MappingView`](collections/mapping_view.md), [`Set`](collections/set.md)

    - [`KeysView`](collections/keys_view.md) → [`MappingView`](collections/mapping_view.md), [`Set`](collections/set.md)

    - [`ValuesView`](collections/values_view.md) → [`MappingView`](collections/mapping_view.md), [`Collection`](collections/collection.md)
