Welcome to the cljs4excel wiki!

Here are some information or questions about how to use cljs4excel. 

## Resolution of the problem: not seeing ClojureScript REPL prompt

## Where is further information about the functions to interact with excel, such as `get-selection`?
  
There are brief description at https://www.cljs4excel.com/
But it may not be detailed enough.
  
Based on the illustration at the above link, `get-selection` gets the content of the selected cells into a matrix (a vector of vectors, where the outer vector are for the rows, that each element is a row.), it passes the matrix to a function `fn`, which can perform transformation on the content. `get-selection` return nil, it produces side effect through the function, `fn`. 

## How to add my own Clojure namespace and functions in the new namespace to process data in excel?

I guess that one can add namespace in the src/cljs4excel hierarchy. Then one may need to perform the building process again:
  
`lein cljsbuild once`
  
`lein resource`
  
Here is an example, <to be provided>
