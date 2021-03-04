The Digraphs GAP package comes with a list of digraph examples that can be loaded using `Digraph("graphname").`
This wiki page explains how to add new examples of named digraphs to the collection.

_N.B. all examples currently implemented are **directed** graphs, and they are all stored as DiSparse6 strings. When a digraph is loaded using `Digraph("graphname")`, it is converted from its DiSparse6 string using the standard `DigraphFromDiSparse6String` method. To encode a named **un**directed graph, you should convert each undirected edge into a pair of directed edges._

To add a digraph example, you will be updating the **named digraphs main database** and the **named digraphs test database**. The named digraphs main database contains DiSparse6 strings, and is loaded into GAP when a user tries to run the `Digraph` operation on a string. The test database is only used in Digraphs extreme and standard tests, to make sure standard functions are working properly. Every named digraph in the main database must have a corresponding entry in the test database, so both need to be updated for the CI to pass.

## What you'll need
- A digraph, `G`. To encode a graph, use a symmetric digraph with no multiple edges.
- The DiSparse6 string of `G` (you can get this in Digraphs using `DiSparse6String(G)`).
- A name for your digraph (here we will use "Andrews Graph").
- At least one property of `G` that you have already computed, for the test database. For example, you may know that your digraph satisfies `DigraphDiameter(G) = 5`. Make sure that the property can be computed in Digraphs using a function that takes only one argument `G`.

## Updating the main digraphs database
The main digraphs database is a record stored in the compressed file `/data/named-ds6.p.gz`. Each component of the record has a lowercase string with no spaces as its name (usually without "graph" at the end - e.g. the component for our "Andrews Graph" will have name `"andrews"`). The value of this component is the digraph's ds6 string.

Adding a digraph requires loading the record from the Pickle file, adding a new record component, and then re-compressing the result. To do this, define the function `AddToDatabase(file, name, value)` as in the snippet below, and then run it with the following arguments:
- `file` set to `"/data/named-ds6.p.gz"`
- `name` set to `"andrews"` (the lowercase, no-spaces version of the digraph name)
- `value` set to the ds6 string, e.g. ``".Ea@_WGxGsyGE@_bcbR"``.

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
AddToDatabase("/data/named-ds6.p.gz", "andrews", ".Ea@_WGxGsyGE@_bcbR");
```
or, if we have the digraph saved as `G`, we can do
```gap
AddToDatabase("/data/named-ds6.p.gz", "andrews", DiSparse6String(G));
```

## Updating the digraphs test database
The digraphs test database is a record stored in the compressed file `/data/named-ds6-test.p.gz`. The component names are the same as for the main database. But the value of each component, rather than a DiSparse6 string, is itself a record specifying the expected results of applying various functions to `G`. The functions to apply should be the component names, while the expected outputs are set as component values. For example, for our new Andrews Graph `G`, we may assign the following test record:
```gap
r := rec();
r.DigraphDiameter := 5;
r.NrSpanningTrees := 537944;
r.IsRegularDigraph := false;
```
This indicates that we have pre-computed the expected outputs `DigraphDiameter(G) = 5`, `NrSpanningTrees(G) = 537944`, and so on. These expected values will be used as tests in the Digraphs package's extreme tests. For the CI tests to pass, at least one expected output per new named digraph should be given. Once you have defined your record of expected values `r` as above, add it to the test file by running `AddToDatabase` as in the previous section, but with the following arguments:
- `file = "/data/named-ds6-test.p.gz"`
- `name = "andrews"` (the lowercase, no-spaces version of the digraph name - make sure this is the same as for the main database you added your digraph to in the previous step)
- `value = r`.

That is:
```gap
AddToDatabase("/data/named-ds6-test.p.gz", "andrews", r);
```
## Mistakes
Running the `AddToDatabase` function above will write over the previous version of the database. Before adding your digraph, you should make a safe copy of the original `/data/named-ds6.p.gz` and `/data/named-ds6-test.p.pz` files in case you make a mistake. Alternatively, you can revert to the original version using Git.

If you accidentally add the wrong ds6 string or for any other reason need to amend a record component which has been saved, you can do the following (after quitting and restarting GAP):
```gap
DIGRAPHS_LoadNamedDiSparse6Strings();
r := DIGRAPHS_NamedDiSparse6Strings;
Unbind(r.andrews);
AddToDatabase("/data/named-ds6.p.gz", "andrews", ".correct_ds6_string?@Os_etc");
```
Make sure you get `true` as output when re-running `AddToDatabase`; this will allow you to verify that the `andrews` name had indeed been unbound and has now been re-written.

## More sophisticated edits
For more sophisticated edits, avoid using the `AddToDatabase` cookie cutter function, and instead edit the record manually. To unpickle, run:
```gap
f := Concatenation(DIGRAPHS_Dir(), "/data/named-ds6.p.gz");  # similarly for named-ds6-test.p.gz
f := IO_CompressedFile(f, "r");
r := IO_Unpickle(f);
IO_Close(f);
```
You are now able to add and delete components manually using e.g. `r.andrews := ".ds6_string_etc@?gfH"` or `Unbind(r.andrews)`. To save your changes to `r`, run:
```gap
f := Concatenation(DIGRAPHS_Dir(), "/data/named-ds6.p.gz");  # similarly for named-ds6-test.p.gz
f := IO_CompressedFile(f, "w");
IO_Pickle(f, r);
IO_Close(f);
```

## Committing the changes
The Digraphs gitignore includes all `.gz` binary files, so to commit your changes you'll need `git add -f data/named-ds6.p.gz` etc.