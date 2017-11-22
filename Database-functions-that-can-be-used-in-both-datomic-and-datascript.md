Something that was used for our first product, but not second, is the eponai.common.database.functions namespace. It contains a macro for declaring database functions that can be used inline as well as put in datomic.

These functions can require namespaces and depend on other database functions, making it possible to structure code better.
