Verifying ORM internals
-----------------------
At any point, you can pause the execution and analyze any model internals. 
`ORM.Dump` method is providen to represent data, changes and relationships
in `String` format.

```vb
System.DebugLog pORM.Dump
```

Debugging SQL request
---------------------
To debug yourSQL  request, you can log the compiled value instead of executing it.

```vb
System.DebugLog DB.Find.From("Users").Compile
```