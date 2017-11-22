Something about how we walk pull patterns, returning only what's changed since the client last read the same query.

One of the value propositions of om.next is that clients have the power to decide what data they want to receive from the server. Clients that require less data can retrieve smaller payloads than clients that require more data, without modifying the API. To bring this idea home during a longer session of client requests, we’re only transmitting any new changes to the attributes a client wants. We’re able to walk the pattern the client provides for each root query, and return only data that’s changed on that path.

What we end up returning from the server is anything that datomic’s and datascript’s transact! function can take as the last argument (i.e. transaction data). As long as the data is sorted by tx/transaction number, we know that what we have is correct. 

We’ve always been unsure how scalable or performant this approach is, and we unfortunately didn’t get to try it at a large scale.

Check out the `one` and `all` functions in the `eponai.server.datomic.query` namespace. Their signature is `[db db-history pull-pattern entity-query]`, where the db-history is filtered with `datomic.api/since` with a t of the last time the entity was called, and the entity-query is a query in our format described in a previous highlight.
