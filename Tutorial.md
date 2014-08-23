This tutorial will take you through the basics of the `ittyon.core` namespace. You may wish to go over the [[concepts]] of the system briefly before beginning.

Ready? Then let's start by requiring `ittyon.core`.

```clojure
(require '[ittyon.core :as i])
```

Next we define a state, which will be kept inside an atom so it can be mutated:

```clojure
(def state (atom i/empty-state))
```

In order to alter this state, we need a valid aspect. For this tutorial, we'll construct a `::timer` aspect that holds a non-negative integer, and counts down over time.

Each entity is allowed only one timer, so we derive from both `::i/aspect` and `::i/singular`.

```clojure
(i/derive ::timer ::i/aspect ::i/singular)
```

Data correctness is important, so we'll pull in the [Intentions](https://github.com/weavejester/intentions) library and define a validation conduct for the aspect.

```clojure
(require '[intentions.core :refer [defconduct]])

(defconduct i/-valid? [:assert ::timer] [state [o e a v t]]
  (and (integer? v) (>= v 0)))
```

Now we're in a position to commit to the state. Let's take a look at it:

```clojure
(i/facts @state)
=> ()
```

As expected, there's nothing in there yet, so let's define a new entity. By default, entities are just UUIDs, and Ittyon provides a function for generating them.

```clojure
(def bomb (i/uuid))
```

Giving this entity the `::i/live?` aspect will add it to the state.

```clojure
(swap! state i/commit [:assert bomb ::i/live? true (i/time)])
```

Now if we look at the facts contained in the state:

```clojure
(i/facts state)
=> ([#uuid "9c145422-aa6a-40be-a017-893c86a7f4df" :ittyon.core/live? true 1408752302512])
```

Now that the entity is live, we can add the timer aspect.

```clojure
(swap! state i/commit [:assert bomb ::timer 10 (i/time)])
```

Unsurprisingly, there are now two facts:

```clojure
(i/facts state)
=> ([#uuid "9c145422-aa6a-40be-a017-893c86a7f4df" :ittyon.core/live? true 1408752302512]
    [#uuid "9c145422-aa6a-40be-a017-893c86a7f4df" :user/timer 10 1408752454796])
```

Let's experiment with changing the bomb's timer to another value.

```clojure
(swap! state i/commit [:assert bomb ::timer 5 (i/time)])

(i/facts state)
=> ([#uuid "9c145422-aa6a-40be-a017-893c86a7f4df" :ittyon.core/live? true 1408752302512]
    [#uuid "9c145422-aa6a-40be-a017-893c86a7f4df" :user/timer 5 1408752454796])
```

As you may have expected, the old fact about the timer has been removed, and the new fact takes its place. This is a result of deriving `::timer` from `::i/singular`.

We can also try changing the value to something invalid:

```clojure
(swap! state i/commit [:assert bomb ::timer -1 (i/time)])

(i/facts state)
=> ([#uuid "9c145422-aa6a-40be-a017-893c86a7f4df" :ittyon.core/live? true 1408752302512]
    [#uuid "9c145422-aa6a-40be-a017-893c86a7f4df" :user/timer 5 1408752454796])
```

In this case, the transition is ignored, and the state remains unchanged.