**Warning: the current implementation is not absolutely secured against SQL injection: PreparedStatement will be implemented in the `develop` branch.**

This section describes some advanced usage with the QueryBuilder. As you have 
probably already noticed, the ORM inherit from the QueryBuilder, so all that 
will be explained here is reusable in the fetching process.

The main advantages of using a QueryBuilder for any requests are
* Safety against SQL injections
* Proper quoting for columns and values
* SQL is validated at compile-time (if you do not abuse of QueryExpression)
* Resuable and extendable queries

`Find`, `Create`, `Update` and `Delete` all have an equivalent in SQL: `SELECT`, 
`INSERT`, `UPDATE`, `DELETE`. You never have to specify any of these when you 
are using the `ORM`. But if you are using the `QueryBuilder` directly, there are 
helpers for that!

```vb
DB.Find.From("Users") // SELECT * FROM `Users`
DB.Insert("Users") // INSERT INTO `Users`
DB.Update("Users") // UPDATE `Users`
DB.Delete("Users") // DELETE `Users`
```

There are also other useful helpers in DB

```vb
DB.Count() // To count a specified column like COUNT ( `id` )
DB.Set() // To define a set of values like ( 'a', 'b', 'c' )
```

Then, you start building pretty much what is required
```vb
DB.Find.From("Users").Where("name", "LIKE", "John")
```

Most dupliaced expression will compile in a single one.
```vb
DB.Find.From("Users").OrderBy("name").OrderBy("id") 
```

This will simply make a sort by `name` and `id` columns.

If you need any complex custom expression, use `DB.Expression`. This piece of 
request will appear raw in the SQL result.
```vb
DB.Expression("TOTAL ( `Users`.`id` )")
```

Never let user input get in that function, the result will not be secured and 
will compromise your application.

Executing your request
----------------------
Once you're done, call QueryBuilder.Execute on a database.
```vb
Dim pRecordSet As RecordSet = DB.Find.From("Users").Where("name", "LIKE", "John").Execute(pDatabase)
```

If no result is found, `Nil` will be returned instead of an empty `RecordSet`. 
If it might be `Nil`, you must check it.
```vb
If pRecordSet <> Nil Then
    // Process data
Else
    // No record founds :(
End If
```

If you do not capture the `RecordSet`, it won't be generated.
```vb
DB.Create("Users").Values("name": "John").Execute(pDatabase)
```
