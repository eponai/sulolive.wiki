Graph QL and om.next like systems with client-side queries need to make sure that the client's cannot receive data they don't have access to. We want to make it easy for developers to express which data a user has access to.
We've solved this by having arbitrary levels of authentication at each "root-query" aka `read`, and every attribute walked by the client-side provided query is checked against a filter, that can decide whether the user should have access to the data.

## Example

Let's go through how we'd specify a `read` for reading a user's shopping cart. We define this read as:
```clj
(defread query/cart
  [{:keys [db db-history query auth]} _ _]
  {:auth ::auth/any-user}
;; this  ^^^^^^^^^^^^^^^ value specifies the level of auth the request needs
;; to access this read.
  {:value (query/one db db-history query {:where   '[[?u :user/cart ?e]]
                                          :symbols {'?u (:user-id auth)}})})
```

The value of `:auth` is used together with our [auth namespace](https://github.com/eponai/sulolive/blob/master/src/eponai/common/auth.cljc) to create a query to see if the user is authorized enough.

If the user has auhtorization to access the data, we get it from the `:value` key. This endpoint executes a database query, retrieving a user's cart entity. The databases `db` and `db-history` is filtered with our [database filters](https://github.com/eponai/sulolive/blob/master/src/eponai/server/datomic/filter.clj). These filters verify that every datom retrieved in the query should be accessible by the user querying.

### About our database filters

We're being very defensive with our database filters. The way they're implemented is that, for every datom, traverse datomic's index in a `specific way`, making sure the user should have access to the data. The `specific way` is a path defined by each attribute. 

A more relaxed way of filtering the data would be to remove unauthorized attributes from the pull pattern and making sure that the query only access the right data. With our approach, we're guarding ourselves from implementation bugs at the cost of performance (which I'll get to). For example:
```
A user X should only ever access its own shopping cart. 
If I'm authorized as user X and I execute query:
  {:find '[[?cart ...]]
   :where '[[_ :user/cart ?cart]]}
It will only return user A's cart, as the other carts are filtered out.
```

### Files of interest

* [`src/eponai/server/parser/read.clj`](https://github.com/eponai/sulolive/blob/master/src/eponai/server/parser/read.clj)
* [`src/eponai/common/auth.cljc`](https://github.com/eponai/sulolive/blob/master/src/eponai/common/auth.cljc)
* [`src/eponai/server/datomic/filter.clj`](https://github.com/eponai/sulolive/blob/master/src/eponai/server/datomic/filter.clj)