ORM supports 3 kind of relationships:
* `BelongsTo`
* `HasMany` and `HasOne`
* `HasManyThrough`

`HasOne` is only a special case of `HasMany` where `ORM.Find` is called instead
of `ORM.FindAll`.

BelongsTo
---------
BelongsTo are implemented through computed property like the following:
```vb
ModelUser.group
    Get As ModelGroup
        Return Me.BelongsTo("group", New ModelGroup)
    Set(value As ORM)
        Me.BelongsTo("group", value)
```

HasMany And HasOne
------------------
HasMany are implemented in a method using the HasMany helper.
```vb
ModelGroup.users As ModelUser
    Return Me.HasMany("group", New ModelUser)
```

The first parameter is the column in the table used for the relationship.

HasOne is implemented using the `ORM.HasOne` helper instead, but it is only an
alias for HasMany. Just make sure you call `ORM.Find` instead of `ORM.FindAll`.

HasManyThrough
--------------
HasManyThrough are a little more complex as you have to specify the pivot table

```vb
ModelUser.projects As ModelProject
    Return Me.HasManyThrough("UsersProjects", "user", "project", New ModelProject)
```

The first parameter is the pivot table, the second is the column in the pivot
table relating the source table and the third parameter is the column in the
pivot table relating the destination table. The last argument is an instance of
the destination model.

You have now defined all the relationships you need to avoid complicated joins!

Add, Remove and Has
-------------------
`ORM.Add`, `ORM.Remove` and `ORM.Has` uses the same syntax:

```vb
pUser.Add("group", pGroup)
```

AddHard and RemoveHard
----------------------
`ORM.Add` and `ORM.Remove` do soft removing by nullifying the corresponding
keys. If you want to delete the related entry when breaking the relationship,
use `ORM.RemoveHard`. `ORM.AddHard` is actually a simple `ORM.Add`. It is a
good thing to define signatures for these special cases. It is covered in the
following section.

Making things easier
--------------------
To deal with relationships, you can use `ORM.Add`, `ORM.Remove` and `ORM.Has`.
These three methods are not very practical as you have to specify everything
every time, but you can make it much simpler by overriding it with a custom
signature like:
```vb
ModelGroup.Add(ParamArray pUsers As ModelUser)
    Return ModelGroup(Super.Add("UsersGroups", "group", "user", pUsers))

ModelGroup.Remove(ParamArray pUsers As ModelUser)
    Return ModelGroup(Super.Add("UsersGroups", "group", "user", pUsers))

ModelGroup.Has(ParamArray pUsers As ModelUser)
    Return ModelGroup(Super.Add("UsersGroups", "group", "user", pUsers))
```
