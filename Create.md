To create a new entry in your database for a given model, the `ORM.Create`
function is given.

All SQL statements are executed in a single transaction to guarantee atomicity
and provide a good performance enhancement.

```vb
pUser = New ModelUser()

pUser.name = "John" // Through a computed property
pUser.Data("name") = "John" // Directly using Data

Call pUser.Create(pDatabase)
```
