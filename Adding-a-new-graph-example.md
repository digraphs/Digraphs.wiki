The Digraphs GAP package comes with a list of graph examples that can be loaded using `Digraph("graphname").`
This wiki page explains how to add new examples of named graphs to the collection.

_N.B. all examples currently implemented are **undirected** graphs, which means they are stored as Graph6 strings rather than Digraph6 strings. When a graph is loaded using `Digraph("graphname")`, each undirected edge gets converted into a pair of directed edges, as per the usual `DigraphFromGraph6String` method._

To add a graph example, you will be updating the **named graphs database** and the **named graphs test database**. The named graphs database contains Graph6 strings, and is loaded into GAP when a user tries to run the `Digraph` operation on a string. The test database is only used in Digraphs extreme and standard tests, to make sure standard functions are working properly. Every named graph in the main database must have a corresponding entry in the test database, so both need to be updated for the CI to pass.

## What you'll need
- A graph (or symmetric digraph with no loops or multiple edges), `G`.
- The Graph6 string of `G` (you can get this in Digraphs using `Graph6String(G)`).
- A name for your graph (here we will use "Andrews Graph").
- At least one property of `G` that you have already computed, for the test database. For example, you may know that your graph satisfies `DigraphDiameter(G) = 5`. Make sure that the property can be computed in Digraphs using a function that takes only one argument `G`.

## Updating the main graphs database
The main graphs database is a record stored in the compressed file `/data/named-g6.p.gz`. Each component of the record has a lowercase string with no spaces as its name (usually without "graph" at the end - e.g. the component for our "Andrews Graph" will have name `"andrews"`). The value of this component is the graph's g6 string.

Adding a graph requires loading the record from the Pickle file, adding a new record component, and then re-compressing the result. To do this, define the function `AddToDatabase(file, name, value)` as in the snippet below, and then run it with the following arguments:
- `file` set to `"/data/named-g6.p.gz"`
- `name` set to `"andrews"` (the lowercase, no-spaces version of the graph name)
- `value` set to the g6 string, e.g. ``"QWHG@@__G?@@s@sOC?CD_p@??@?"``.

```gap
AddToDatabase := function(file, name, value)
  local r, f;
  f := Concatenation(DIGRAPHS_Dir(), file);
  f := IO_CompressedFile(f, "r");
  r := IO_Unpickle(f);
  IO_Close(f);
  if name in RecNames(r) then
    return false;
  fi;
  r.(name) := value;
  f := Concatenation(DIGRAPHS_Dir(), file);
  f := IO_CompressedFile(f, "w");
  IO_Pickle(f, r);
  IO_Close(f);
  return true;
end;
```

In our example case, we would therefore be running:
```gap
AddToDatabase("/data/named-g6.p.gz", "andrews", "QWHG@@__G?@@s@sOC?CD_p@??@?");
```
or, if we have the graph saved as `G`, we can do
```gap
AddToDatabase("/data/named-g6.p.gz", "andrews", Graph6String(G));
```

## Updating the graphs test database
The graphs test database is a record stored in the compressed file `/data/named-g6-test.p.gz`. The component names are the same as for the main database. But the value of each component, rather than a Graph6 string, is itself a record specifying the expected results of applying various functions to `G`. The functions to apply should be the component names, while the expected outputs are set as component values. For example, for our new Andrews Graph `G`, we may assign the following test record:
```gap
r := rec();
r.DigraphDiameter := 5;
r.NrSpanningTrees := 537944;
r.IsRegularDigraph := false;
```
This indicates that we have pre-computed the expected outputs `DigraphDiameter(G) = 5`, `NrSpanningTrees(G) = 537944`, and so on. These expected values will be used as tests in the Digraphs package's extreme tests. For the CI tests to pass, at least one expected output per new named graph should be given. Once you have defined your record of expected values `r` as above, add it to the test file by running `AddToDatabase` as in the previous section, but with the following arguments:
- `file = "/data/named-g6-test.p.gz"`
- `name = "andrews"` (the lowercase, no-spaces version of the graph name - make sure this is the same as for the main database you added your graph to in the previous step)
- `value = r`.

That is:
```gap
AddToDatabase("/data/named-g6-test.p.gz", "andrews", r);
```
## Mistakes
Running the `AddToDatabase` function above will write over the previous version of the database. Before adding your graph, you should make a safe copy of the original `/data/named-g6.p.gz` and `/data/named-g6-test.p.pz` files in case you make a mistake. Alternatively, you can revert to the original version using Git.

If you accidentally add the wrong g6 string or for any other reason need to amend a record component which has been saved, you can do the following (after quitting and restarting GAP):
```gap
DIGRAPHS_LoadNamedGraph6Strings();
r := DIGRAPHS_NamedGraph6String;
Unbind(r.andrews);
AddToDatabase("/data/named-g6.p.gz", "andrews", "correct_g6_string?@Os_etc");
```
Make sure you get `true` as output when re-running `AddToDatabase`; this will allow you to verify that the `andrews` name had indeed been unbound and has now been re-written.

## More sophisticated edits
For more sophisticated edits, avoid using the `AddToDatabase` cookie cutter function, and instead edit the record manually. To unpickle, run:
```gap
f := Concatenation(DIGRAPHS_Dir(), "/data/named-g6.p.gz");  # similarly for named-g6-test.p.gz
f := IO_CompressedFile(f, "r");
r := IO_Unpickle(f);
IO_Close(f);
```
You are now able to add and delete components manually using e.g. `r.andrews := "g6_string"` or `Unbind(r.andrews)`. To save your changes to `r`, run:
```gap
f := Concatenation(DIGRAPHS_Dir(), "/data/named-g6.p.gz");  # similarly for named-g6-test.p.gz
f := IO_CompressedFile(f, "w");
IO_Pickle(f, r);
IO_Close(f);
```

## Committing the changes
The Digraphs gitignore includes all `.gz` binary files, so to commit your changes you'll need `git add -f data/named-g6.p.gz` etc.