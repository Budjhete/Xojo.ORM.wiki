Fetching a single model
-----------------------
```vb
pUser = New ModelUser
pUser.Where("name", "=", "John") // Using conditional expression
Call pUser.Find(pDatabase)

pUser = New ModelUser(New Dictionary("id": 5)) // from a dictionary of criterias

Dim pAdministrator As ModelUser = New ModelUser(pUser) // New ModelUser(pUser.Pks)

pUser = New ModelUser(pRecordSet) // from a RecordSet
```

Whenever you want to know if what you have fetched exists, just call 
`ORM.Loaded`.

```vb
If pUser.Loaded Then
    // Do some work
Else
    // Do other work (like creating a new model!)
End If
```

This method will check if any defined primary key `ORM.PrimaryKeys` has a `Nil` 
value and otherwise returns `True`.

Fetching multiple models
------------------------
```vb
pUser = New ModelUser
pUser.Where("group", "=", 1)
pRecordSet = pUser.FindAll(pDatabase) // returns all users from group 1
```

Then you can fetch the data by looping through the `RecordSet`

```vb
While Not pRecordSet.EOF
    Dim pUser As New ModelUser(pRecordSet)
    // Do stuff with your user...
WEnd
```
