This tutorial will take you through the basics of the `ittyon.core` namespace. You may wish to go over the [[concepts]] of the system briefly before beginning.

### Setting up

Ready? Then let's start by requiring `ittyon.core`.

```clojure
(require '[ittyon.core :as i])
```

Next we define a new, empty state, which will be kept inside an atom so it can be mutated:

```clojure
(def state (atom (i/state)))
```

In order to alter this state, we need a valid aspect. For this tutorial, we'll construct a `::timer` aspect that holds a non-negative number, and counts down over time.

Each entity is allowed only one timer, so we derive from both `:ittyon/aspect` and `:ittyon/singular`.

```clojure
(i/derive ::timer :ittyon/aspect :ittyon/singular)
```

Data correctness is important, so we'll pull in the [Intentions](https://github.com/weavejester/intentions) library and define a validation conduct for the aspect.

```clojure
(require '[intentions.core :refer [defconduct]])

(defconduct i/-valid? [:assert ::timer] [state [o e a v t]]
  (and (number? v) (>= v 0)))
```

### Changing the state

Now we're in a position to commit to the state. Let's take a look at it:

```clojure
(i/facts @state)
=> ()
```

As expected, there's nothing in there yet, so let's define a new entity. By default, entities are just UUIDs, and Ittyon provides a function for generating them.

```clojure
(def bomb (i/uuid))
```

Next we need to add this entity to the state. We can do this with the `ittyon.core/commit` function and the special `:ittyon/live?` aspect. This aspect needs to be committed to add a new entity to a state.

```clojure
(swap! state i/commit [:assert bomb :ittyon/live? true (i/time)])
```

Now if we look at the facts contained in the state:

```clojure
(i/facts @state)
=> ([#uuid "9c145422-..." :ittyon/live? true 1408752302512])
```

Now that the entity is live, we can add the timer aspect.

```clojure
(swap! state i/commit [:assert bomb ::timer 10 (i/time)])
```

Unsurprisingly, there are now two facts:

```clojure
(i/facts @state)
=> ([#uuid "9c145422-..." :ittyon/live? true 1408752302512]
    [#uuid "9c145422-..." :user/timer 10 1408752454796])
```

Let's experiment with changing the bomb's timer to another value.

```clojure
(swap! state i/commit [:assert bomb ::timer 5 (i/time)])

(i/facts @state)
=> ([#uuid "9c145422-..." :ittyon/live? true 1408752302512]
    [#uuid "9c145422-..." :user/timer 5 1408752454796])
```

As you may have expected, the old fact about the timer has been removed, and the new fact takes its place. This is a result of deriving `::timer` from `:ittyon/singular`.

We can also try changing the value to something invalid:

```clojure
(swap! state i/commit [:assert bomb ::timer -1 (i/time)])

(i/facts state)
=> ([#uuid "9c145422-..." :ittyon/live? true 1408752302512]
    [#uuid "9c145422-..." :user/timer 5 1408752454796])
```

In this case, the transition is ignored, and the state remains unchanged.

### Reacting to a change in state

So we have an aspect with validation, but currently it doesn't actually do anything. This is where reactions come in. An reaction can be defined for when an aspect is asserted or revoked, and is a way of making the state respond to events.

In this case, we'll create a reaction that destroys the entity when the timer reaches zero. Destroying an entity can be achieved by revoking the `::i/live?` aspect.

```clojure
(defconduct i/-react [:assert ::timer] [state [o e a v t]]
  (if (zero? v)
    [[:revoke e :ittyon/live? true t]]))
```

Because Ittyon's state structure is immutable, we can test that this works without changing the value of the `state` atom.

```clojure
(i/facts (i/commit @state [:assert bomb ::timer 0 (i/time)]))
=> ()
```

And there's the empty state. The bomb's timer has reached zero, and has been destroyed, or would be, if we used `swap!` to update the state atom instead of just peeking at the value.

### Reacting to a change in time

Ideally the bomb's timer should also count down over time. To do this we create a reaction for a `:tick` event. This is a similar structure to a transition, but lacks the `value` element:

```clojure
[:tick entity aspect time]
```

We can determine the value of timer by working out the difference between when the timer was last changed and the current time. To find when the timer was changed, we need to query the state.

The default empty state looks like this:

```clojure
(i/state)
=> {:snapshot {}, :index {}}
```

The state index allows us to efficiently query the state. By default there are three indexes, and their names correspond to the order of the indexed data.

```clojure
{:eavt {entity {aspect {value time}}}
 :aevt {aspect {entity {value time}}}
 :avet {aspect {value {entity time}}}
```

We know the entity and aspect, but need to discover the value and time. Let's use the `:eavt` index to look them up:

```clojure
(get-in @state [:index :eavt bomb ::timer])
=> {5 1408752454796}
```

Because `::timer` derives from `:ittyon/singular`, we know that this map will only ever have one entry.

```clojure
(defconduct i/-react [:tick ::timer] [state [o e a t1]]
  (let [[v0 t0] (first (get-in state [:index :eavt e a]))
        diff    (/ (- t1 t0) 1000.0)
        v1      (max 0 (- v0 diff))]
    (if (not= v0 v1)
      [[:assert e a v1 t1]])))
```

Ittyon uses time in milliseconds, but we want the timer to work in seconds, so the time difference is divided by 1000. We also want to prevent the timer from falling below zero, so we're using `max` to force an minimum of 0 (as `(max 0 -1)` is `0`).

### Changing the time

The `ittyon.core/tick` function sends tick events to the state, which results in zero or more reactions. In this case, we have one reaction from `::timer`.

```clojure
(swap! state i/tick (i/time))
```

This will likely result in an empty state, as the timer will have expired and have destroyed the bomb entity as a reaction.

So let's start from the top, but this time we'll add a periodically executed `i/tick` in a background thread, courtesy of the `ittyon.core/periodically` function.

```clojure
(def stop-ticker!
  (i/periodically 60 #(swap! state i/tick (i/time))))

(swap! state i/commit [:assert bomb :ittyon/live? true (i/time)])
(swap! state i/commit [:assert bomb ::timer 100 (i/time)])
```

If we query the state now, we should see the timer automatically decreasing over time:

```clojure
(i/facts @state)
=> ([#uuid "9c145422-..." :user/timer 91.91800000000092 1408850043920]
    [#uuid "9c145422-..." :ittyon/live? true 1408850035834])
```

The `ittyon.core/periodically` function returns a zero-argument function that, when called, stops the periodically thread. In the above case, this has been bound to `stop-ticker!`.

### Transactions

It's often useful to group transitions. In Ittyon, an ordered collection of transitions is called a transaction, and can be applied to a state with `ittyon.core/transact`:

```clojure
(swap! state i/transact
       [[:assert bomb :ittyon/live? true (i/time)]
        [:assert bomb ::timer 100 (i/time)]])
```

Not only is this obviously more convenient, `transact` also adds the last transaction to the `:last-transact` key on the state.

```clojure
(:last-transact @state)
=> [[:assert bomb :ittyon/live? true (i/time)]
    [:assert bomb ::timer 100 (i/time)]]
```

This allows watches set on the state atom to know which transitions have been committed to the atom since it was last changed. For example, we could log all transitions to STDOUT:

```clojure
(add-watch state :logger
           (fn [_ _ _ s]
             (doseq [t (:last-transact s)]
               (prn t)))
```

We can also use this to set up other side-effectful operations in a way that's minimally invasive.