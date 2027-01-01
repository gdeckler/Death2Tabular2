Open View > Live DAX and check the server and catalog. Run this query to test the connection without referencing any tables.

```dax
EVALUATE ROW("Answer", 6 * 7)
```

Expect one row with 42 in the Answer column. Live DAX reads the connected model, so unsaved editor changes may be absent from the result.
