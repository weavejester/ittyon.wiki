## State

Ittyon stores state as a set of **facts**. A fact is a vector of four
elements:

```clojure
[entity aspect value time]
```

An **entity** is a unique identifier. Ittyon uses UUIDs for this
purpose.

An **aspect** is a namespaced keyword, usually one derived from
`:ittyon.core/aspect`.

A **value** is any immutable value.

A **time** is a positive integer that ascends over time. Ittyon uses
[Unix time](https://en.wikipedia.org/wiki/Unix_time) for this purpose.

These values are often abbreviated to `[e a v t]`.