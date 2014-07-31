# Relationships
Relationships are very important for models, otherwise they will feel lonely. This ORM supports 3 kind of relationships:
* ```BelongsTo```
* ```HasMany and HasOne```
* ```HasManyThrough```

```HasOne``` is only a special case of ```HasMany``` where you call ```Find``` instead of ```FindAll```.

#### BelongsTo
BelongsTo are implemented through computed property like the following:

```vb
ModelUser.group
    Get As ModelGroup
        Return Me.BelongsTo("group", New ModelGroup)
    Set(value As ORM)
        Me.BelongsTo("group", value)
```

#### HasMany And HasOne
HasMany are implemented in a method using the HasMany helper.

```vb
ModelGroup.users As ModelUser
    Return ModelUser(Me.HasMany(New ModelUser, "group")) // The second parameter is the column in Users that relates to the group it belongs
```

HasOne is implemented using the ```ORM.HasOne``` helper instead, but it is only an alias for HasMany. Just make sure you call ```ORM.Find``` instead of ```ORM.FindAll```.

#### HasManyThrough
HasManyThrough are a little more complex as you have to specify the pivot table

```vb
ModelUser.projects As ModelProject
    Return ModelProject("UsersProjects", "user", "project", New ModelProject)
```

You have now defined all the relationships you need to avoid complicated joins!

To deal with relationships, you can use ```ORM.Add```, ```ORM.Remove``` and ```ORM.Has```. These three methods are not very practical as you have to specify everything every time, but you can make it much simpler by overriding it with a custom signature like:

```vb
ModelGroup.Add(ParamArray pUsers As ModelUser)
    Return ModelGroup(Super.Add("UsersGroups", "group", "user", pUsers))

ModelGroup.Remove(ParamArray pUsers As ModelUser)
    Return ModelGroup(Super.Add("UsersGroups", "group", "user", pUsers))

ModelGroup.Has(ParamArray pUsers As ModelUser)
    Return ModelGroup(Super.Add("UsersGroups", "group", "user", pUsers))
```

Now, you have friendly methods to deal with relationships :)