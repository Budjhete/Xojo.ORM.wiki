Let's say we have the following table definition

**Users**
```sql
CREATE TABLE `Users` (
    `id` INTEGER PRIMARY KEY,
    `group` INTEGER REFERENCES Groups(id),
    `username` TEXT NOT NULL,
    `password` TEXT, --- unset password is NULL
    UNIQUE ( `username` )
);
```

**Groups of users**
```sql
CREATE TABLE `Groups` (
    `id` INTEGER PRIMARY KEY,
    `user` INTEGER REFERENCES Users(id), --- an administrator
    `name` TEXT NOT NULL,
    UNIQUE ( `name` )
);
```

**Projects for users**
```sql
CREATE TABLE `Projects` (
    `id` INTEGER PRIMARY KEY,
    `name` TEXT NOT NULL,
);
```

**Projects membership**
```sql
CREATE TABLE `UsersProjects` (
    `project` INTEGER REFERENCES Projects(id),
    `user` INTEGER REFERENCES Users(id),
    `role` TEXT, -- role occupied by the member
    PRIMARY KEY ( `project`, `user` )
);
```

In order to abstract these table, you have to created models
subclassing `ORM`.
```vb
ModelUser As ORM

ModelGroup As ORM

ModelProject As ORM

ModelUserProject As ORM
```

Prepending `Model` is a recommended convention, but you can call the models the 
way you want.

Table name
----------
The basic definition of a model implies the definition of `ORM.TableName` and 
`ORM.PrimaryKey` functions in your model. `ORM.TableName` will tell the ORM where 
your model is stored in the database and `ORM.PrimaryKey` will indicate which row
identifies it uniquely.
```vb
ModelUser.TableName As String
    Return "Users"
```

Primary key
-----------
`ORM.PrimaryKey` is defaulted to `"id"`, but if your model has a custom primary 
key name, you must override`ORM.PrimaryKey`
```vb
In ModelUser.PrimaryKey
    Return "id"
```

Columns
-------
Also, for convenience, you can define computed properties for your table columns 
like so
```vb
In ModelUser.user
    Get As String
        Return Me.Data("user")
    Set(value As String)
        Me.Data("user") = value
```

It is very useful to define computed properties with built-in types like 
`String`, `Date` or `Integer`. Be cautious with `Nil` values, as native types 
cannot take that value nor return it.

**Object**

If you use an object like a `Date`, ensure that your property is immuable from
outside by setting and returning a copy of it.

The ORM will compare the provided value with its internal value, so if it's sharing
the same reference, it will never change.

```vb
Get As Date
    Return New Date(Me.Data("date"))
Set
    Me.Data("date") = new Date(value)
```

Handling multiple primary keys
------------------------------
It often happens that models have multiple column as a primary key or simply 
does not have any. To implement those behaviours, just overload `ORM.PrimaryKeys`
and return an array of primary keys.
```vb
In ModelUser.PrimaryKeys As String()
    Return Array("username", "email")
```

At any moment, you can fetch your primary key values with `ORM.Pks`, which 
returns a dictionary of column to value.
```vb
Dim pPks As Dictionary = pUser.Pks
```

At this point, your models are ready to use. You only need to define 
[relationships](Relationships) with other models.