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

Contributing
------------
If you have ideas or patches to improve the ORM, please don't hesitate to get in touch 
with us. Send us a pull request or create a new issue right here on GitHub.
