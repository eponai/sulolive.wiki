Graph QL and om.next like systems with client-side queries need to make sure that the client's cannot receive data they don't have access to. We want to make it easy for developers to express which data a user has access to.
We've solved this by having arbitrary levels of authentication at each "root-query" aka `read`, and every attribute walked by the client-side provided query is checked against a filter, that can decide whether the user should have access to the data.

Files of interest:

* [`src/eponai/server/parser/read.clj`](https://github.com/eponai/sulolive/blob/master/src/eponai/server/parser/read.cljc)
* [`src/eponai/common/auth.cljc`](https://github.com/eponai/sulolive/blob/master/src/eponai/common/auth.cljc)
* [`src/eponai/server/datomic/filter.clj`](https://github.com/eponai/sulolive/blob/master/src/eponai/server/datomic/filter.cljc)