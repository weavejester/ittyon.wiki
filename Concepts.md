## State

Ittyon stores state as a set of **facts**. A fact is a vector of four elements:

```clojure
[entity aspect value time]
```

An **entity** is a unique identifier. Ittyon uses UUIDs for this purpose.

An **aspect** is a namespaced keyword, usually one derived from `:ittyon.core/aspect`.

A **value** is any immutable value.

A **time** is a positive integer that ascends over time. Ittyon uses [Unix time](https://en.wikipedia.org/wiki/Unix_time) for this purpose.

These values are often abbreviated to `[e a v t]`.

## Aspects

Clojure allows hierarchical relationships to be defined between keywords via `derive`, and Ittyon takes advantage of this system to allow aspects to share common behavior.

Ittyon comes with two base aspects you can derive from:

* `ittyon.core/aspect`
* `ittyon.core/singular`

All of your aspects should derive from `:ittyon.core/aspect`. This adds basic validation, such as ensuring the entities are UUIDs, and the time is a positive integer.

It also provides a way of atomically removing an entity via the `:ittyon.core/live?` aspect. This can only be true, and must be set on an entity before any other aspects can be set. When this aspect is removed, the entity is removed.

By default, aspects can have multiple values per entity. The `:ittyon.core/singular` aspect forces an aspect to have only one value per entity. When a new value is asserted, the old value is revoked.

## Transitions

Facts can be added or removed to a state through the use of **transitions**. Transitions contain the same elements as facts, prefixed with an **op**.

```clojure
[op entity aspect value time]
```

The op is a keyword of either `:assert`, which adds a new fact, or `:revoke`, which removes an existing fact.

Transitions are applied to a state with the `ittyon.core/commit` function. When a transaction is committed, three steps are followed:

1. Validation
2. Indexing
3. Reactions