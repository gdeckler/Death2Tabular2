Enable View > Automatic IntelliSense for suggestions as you type. Press Ctrl+Space to request suggestions manually.

If your model has a Sales table with an Amount column, try the following measure expression and check the argument order shown in the function signature.

```dax
SUM ( 'Sales'[Amount] )
```
