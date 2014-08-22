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