`QueryBuilder` supports a simple caching mechanism for `SELECT` operations.

You only have to specify a cached-until-`Date` argument as second parameter:
```vb
Dim pRecordSet = DB.Find.From("Users").Execute(pDatabase, pDate)
```

The `RecordSet` will be cached and refreshed when `pDate` will expire.