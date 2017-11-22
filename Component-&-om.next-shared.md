Using Stuart Sierra’s Component library worked very well for us. Having the entire system in a map passed to our endpoints and `om.next/parser` functions (read & mutate) made our code naturally well structured. It also made it very easy to create fakes for our external dependencies, which made it easy to eventually create a demo version of the app and open source it. 

Knowing that this is a well known pattern in the Clojure community on the server, we also took the same concept to the frontend, sticking the entire “client system map” or “client components” in the om.next reconciler’s `:shared` map. This gave us the same power to select which version components to use at dev/production time. The `:shared` map is passed to each ui component and it’s also available for the `om.next/parser` functions.

Another property we added to using the `:shared` map was that we instantiate the components lazily (whenever they are used). This works well with ClojureScript’s module loading system, because only the namespaces using the components in the `:shared` map will reference the component’s namespace, hence ClojureScript will move these components into the smallest possible module. See: 
```
eponai.common.shared
```
