## Defining models
Let's say we have the following table definition

Our users

```sql
CREATE TABLE `Users` (
    `id` INTEGER PRIMARY KEY,
    `group` INTEGER REFERENCES Groups(id),
    `username` TEXT NOT NULL,
    `password` TEXT, --- unset password is NULL
    UNIQUE ( `username` )
);
```

Our groups of users

```sql
CREATE TABLE `Groups` (
    `id` INTEGER PRIMARY KEY,
    `user` INTEGER REFERENCES Users(id), --- an administrator
    `name` TEXT NOT NULL,
    UNIQUE ( `name` )
);
```

Some projects for our users

```sql
CREATE TABLE `Projects` (
    `id` INTEGER PRIMARY KEY,
    `name` TEXT NOT NULL,
);
```
And project memberships

```sql
CREATE TABLE `UsersProjects` (
    `project` INTEGER REFERENCES Projects(id),
    `user` INTEGER REFERENCES Users(id),
    `role` TEXT, -- role occupied by the member
    PRIMARY KEY ( `project`, `user` )
);
```

We need models to map those data conveniently. Let's create classes that subclass ORM.

```vb
ModelUser As ORM

ModelGroup As ORM

ModelProject As ORM

ModelUserProject As ORM
```

Prepending "Model" is a recommended convention, but you can call the models the way you wish.

The basic definition of a model implies the definition of ```ORM.TableName``` and ```ORM.PrimaryKey``` functions in your model. ```ORM.TableName``` will tell the ORM where your model is stored in the database and ```ORM.PrimaryKey``` will indicate which row it is related to.

By default, the ORM pluralizes the class name without the "Model" prefix, but if you need a custom table name, you must override ORM.TableName

```vb
ModelUser.TableName As String
    Return "Users"
```

By default, the ORM defines ```PrimaryKey``` as "id", but if your model has a custom primary key name, you must override ```ORM.PrimaryKey```

```vb
In ModelUser.PrimaryKey
    Return "id"
```

Also, for convenience, you can define computed properties for your table columns like so

```vb
In ModelUser.user
    Get As String
        Return Me.Data("user")
    Set(value As String)
        Me.Data("user") = value
```

It is very useful to define computed properties with built-in types like String, Date or Integer. Be cautious with ```Nil``` values, as native types cannot take that value nor return it.

When using ORM as a Control, computed properties might are set without any consent. Yet, we are looking forward solution to this problem.

### Handling multiple primary keys
It often happens that models have multiple column as a primary key or simply does not have any. To implement those behaviours, just overload PrimaryKeys and return an array of primary keys.

```vb
In ModelUser.PrimaryKeys As String()
    Return Array("username", "email")
```

At any moment, you can fetch your primary key values with ORM.Pks, which returns a dictionary of column to value.

```vb
Dim pPks As Dictionary = pUser.Pks
```

All right! At this point, your models are ready-to-use! But not so fast, as we can make things better.