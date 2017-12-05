An old namespace we used for our first product is the `eponai.common.database.functions` namespace.

It contains a macro for defining functions that can be used from ClojureScript and Clojure as well as a Datomic function. The tricky thing with Datomic functions is that they are supposed to be serializable, not in the `java.io.Serializable` sense, but in the sense that they can be sent over the wire, stored in Datomic, read back out and executed. You can create Datomic functions with the `datomic.api/function` call which takes code, params, language and which namespaces to require. The problem is that you can't freely split functions apart and reuse functionally, as you normaly do with functions, as there's no way to compose functions. This is exactly what the `def-dbfn` macro does.

The `eponai.common.database.functions/def-dbfn` macro creates a function that can be used from code, and it has metadata with the `datomic.api/function` which composed together with its dependencies. The `datomic.api/function` can be retrieved by calling `eponai.common.database.functions/dbfn` with the function defined with `eponai.common.database.functions/def-dbfn`.

## Composing datomic functions

The `eponai.common.database.functions/def-dbfn` is like `clojure.core/defn` but it takes a map of `:requires` (namespaces to require) and `:deps` which is a sequence of other functions (that have been defined with def-dbfn) it depends on.

In this example we'll define 2 functions, `silent-cas` and `silent-cas-update`. 

* `silent-cas` compares the current value for an attribute of an entity, and if they are equal, sets a new value.
* `silent-cas-update` compares the current value with a passed one, sets the new value by running a function on the current value.

Edit: after having written the example, I realize that you can't pass the function as I have to the database function, but hopefully you get the idea.

```clj

(def-dbfn silent-cas {:requires ['[datomic.api]]}
  [db entity attr value new-val]
  (when (= value (get (datomic.api/entity db entity) attr))
    [[:db/add entity attr new-val]]))

(comment
  ;; Callable from Clojure or ClojureScript as it's just a function.
  (silent-cas db 1 :foo/bar 2 3)
  
  ;; Can return a `datomic.api/function` by calling dbfn on it.
  (dbfn silent-cas) 
  ;; outputs =>
  #db/fn{:lang :clojure,
         :imports [],
         :requires [[datomic.api]],
         :params [db entity attr value new-val],
         :code "(when (= value (get (datomic.api/entity db entity) attr)) [[:db/add entity attr new-val]])"})

(def :^dynamic cas)
(def-dbfn silent-cas-update {:requires ['[datomic.api]]
                             :deps     [{:dbfn silent-cas :provides 'cas}]}
  [db entity attr value f]
  (cas db entity attr value (f (get (datomic.api/entity db entity) attr))))

(comment
  (dbfn silent-cas-update)
  ;; outputs =>
  ;; The silent-cas function is inlined in the let expression.
  #db/fn{:lang :clojure,
         :imports [],
         :requires [[datomic.api]],
         :params [db entity attr value f],
         :code "(clojure.core/let [cas (clojure.core/cond-> (clojure.core/fn [db entity attr value new-val] (do (clojure.core/require (quote [datomic.api]))) (when (= value (get (datomic.api/entity db entity) attr)) [[:db/add entity attr new-val]])) (clojure.core/or nil false) (clojure.core/memoize))] (cas db entity attr value (f (get (datomic.api/entity db entity) attr))))"})

```

If you look at the end of the let expression in the silent-cas-update's :code string, you can see that there's an option to define dependencies to be memoized or not. It was useful for our use case at the time.