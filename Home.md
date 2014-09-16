**Warning: the current implementation is not absolutely secured against SQL injection: PreparedStatement will be implemented in the `develop` branch.**

What's so great about it?
-------------------------
* It is database-independant ;
You may fetch a model from a database and save it in another if that pleases you! Also, basic SQL is used, so it is compatible with pretty much any database supported by Xojo ;
* It is elegant: it implements closures for doing builder-like syntax, function parameters and name are consistent and exploit ParamArray and Pair ;
* It is fast and memory efficient: do not fear an overheap, ORM is nearly stateless and does not load unecessary information ;
* it is based on native class such as RecordSet and Database ;
* it is unit-tested and shall not break! 
* it is event-driven ;
* ORM and QueryBuilder inherit from Control and are fully qualified as such ;
* it is extensively documented.

Quick tour of ORM internals
---------------------------
ORM is coded surprisingly simply. It has 4 internal state: ```mData```, ```mChanged```, ```mAdd``` and ```mRemove```.
* mData contains fetched data matching the content of the database.
* mChanged contains the changes done by the user
* mAdd contains the added related models
* mRemove contains the removed related models

All other information are deduced from these information.

Using ORM is very simple. They are designed to make programming efficient. For the following examples, two models will be defined: ModelUser and ModelGroup, both inheriting from ORM. Reading this section in order should prepare you for creating and using your own models.

User and Group models are available in the module for testing purposes and examples.

Relationships
-------------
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

## Basic model utilization
This section convers basic model utilization.







## Changing your models
Changing models is done through ```ORM.Data```

```vb
pUser.Data("name") = "John"

Call pUser.Data("name", "John") // can be used like a closure
```

Using a dictionary of values

```vb
pDictionary As New Dictionary("name": "John")
pUser.Data(pDictionary) // Using any dictionary
```

Using a ParamArray of Pair

```vb
pUser.Data("name" : "John") // Using a ParamArray of Pair
```

Or using predefined computed property

```vb
pUser.name = "John" // Using a precomputed property
```

### Adding and removing relationship
With ```HasMany``` and ```HasOne```

```vb
pvbUser.Add("group", pGroup)

pUser.Remove("group", pGroup)
```

With HasManyThrough

```vb
pUser.Add("UsersGroups", "user", "group", pGroup)

pUser.Remove("UsersGroups", "user", "group", pGroup)
```

It is explicit, but you can avoid specifying all these parameters by writing a signature for ```Add``` and ```Remove``` specifically for the ```ModelGroup```.

```vb
In ModelUser.Add(ParamArray pGroups As ModelGroup)
    Return Add("UsersGroups", "user", "group", pGroups)
```

Now you may write

```vb
pUser.Add(pGroup)
```

## Updating your changes
Sending your changes back in the database is done through ```ORM.Update```.

```vb
Call pUser.Update(pDatabase)
```

ORM.Update throws an ```ORMException``` if it happens not to be loaded.

If your model might be unloaded, you will prefer the ```ORM.Save``` method which call ```ORM.Create``` if ORM.Loaded is False

```vb
Call pUser.Save(pDatabase)
```



## Make complex request with the QueryBuilder
This section describes some advanced usage with the QueryBuilder. As you have probably already noticed, the ORM inherit from the QueryBuilder, so all that will be explained here is reusable in the fetching process.

The main advantages of using a QueryBuilder for any requests are
* Safety against SQL injections
* Proper quoting for columns and values
* SQL is validated at compile-time (if you do not abuse of QueryExpression)
* Resuable and extendable queries

Find, Create, Update and Delete all have an equivalent in SQL: SELECT, INSERT, UPDATE, DELETE. You never have to specify any of these when you are using the ORM. But if you are using the QueryBuilder directly, there are helpers for that!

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
An interesting feature is that most duplicate expressions will compile into a single one

```vb
DB.Find.From("Users").OrderBy("name").OrderBy("id") 
```

This will simply make a sort by name and id columns.

If you need any complex custom expression, use DB.Expression. This piece of request will appear raw in the SQL result.
```vb
DB.Expression("TOTAL ( `Users`.`id` )")
```

### Executing your request
Once you're done, call QueryBuilder.Execute on a database.

```vb
Dim pRecordSet As RecordSet = DB.Find.From("Users").Where("name", "LIKE", "John").Execute(pDatabase)
```

If no result is found, Nil will be returned instead of an empty RecordSet. If it might be Nil, you must check it.

```vb
If pRecordSet <> Nil Then
    // Process data
Else
    // No record founds :(
End If
```

If you do not capture the ```RecordSet```, it won't be generated.

```vb
DB.Create("Users").Values("name": "John").Execute(pDatabase)
```

### Debugging your request
To debug your request, you can log the compiled value instead of executing it.

```vb
System.DebugLog DB.Find.From("Users").Compile
```

This is useful to identify your mistakes, or a bug in ORM.

## Contributing
If you have ideas or patches to improve the ORM, please don't hesitate to get in touch with us. Send us a pull request or create a new issue right here on GitHub.
