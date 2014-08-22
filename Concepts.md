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

## Transitions

Facts can be added or removed to a state through the use of **transitions**. Transitions contain the same elements as facts, prefixed with an **op**.

```clojure
[op entity aspect value time]
```

The op is a keyword of either `:assert`, which adds a new fact, or `:revoke`, which removes an existing fact.

Transitions are applied to a state with the `ittyon.core/commit` function. Committing involves three operations: validation, indexing and reactions.

**Validation** determines whether a transition is valid for a particular state. If a transaction isn't valid, committing it will have no effect on the state.

**Indexing** allows state data to be more efficiently queried. Each time a transition is successfully committed to the state, the state's indexes must be updated.

**Reactions** are triggered by a change in state or time, and produce a list of transitions to be applied to the state. A single transition applied by the user may trigger many reaction transitions.