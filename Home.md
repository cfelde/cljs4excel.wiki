Welcome to the cljs4excel wiki!

Here are some information or questions about how to use cljs4excel. 

## Where is further information about the functions to interact with excel, such as `get-selection`?
  
There are brief description at https://www.cljs4excel.com/
But it's not detailed enough.

## How to add my own Clojure namespace and functions in the new namespace to process data in excel?

I guess that one can add namespace in the src/cljs4excel hierarchy. Then one may need to perform the building process again:
  
`lein cljsbuild once`
  
`lein resource`
  
Here is an example, <to be provided>
