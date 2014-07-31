### Properly clearing data
ORM offers 3 way to clear internal data and one to reset them:
* ```ORM.Clear``` clears changes, not data
* ```ORM.Unload``` clears the primary keys
* ```ORM.UnloadAll``` clears data, not changes
* ```ORM.Reset``` clears the QueryBuilder (inherited)
* ```ORM.Reload``` which call Unload then call Find

```ORM.Clear``` is used mainly for clearing

```ORM.Unload``` is useful for making in-place copies of your models.

Use these methods with caution. Events will be thrown to give you scopes to cancel these operations. Event-driven model is covered below.