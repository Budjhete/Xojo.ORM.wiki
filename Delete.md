## Deleting existing entries
Removing an entry from the database is straight forward!

```vb
Call pUser.Delete(pDatabase)
```

```ORM.Delete``` throws an ```ORMException``` if it happens not to be loaded.