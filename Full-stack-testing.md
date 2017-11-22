By having most of our client code and UI code written in .cljc, we both get server side rendering (SSR) and makes it quite easy to write full stack tests. Running the entire app within the same JVM.

Checkout `eponai.fullstack2.tests` in the test directory. I've regretted calling this namespace tests many times, but we never got around to renaming it.

The eponai.fullstack2.tests namespace executes tests by doing om.next mutations and reads, against a "client" (om.next reconciler) hooked up to a server in the same process. We had a lot more in store for these tests, but we never got around to it.
