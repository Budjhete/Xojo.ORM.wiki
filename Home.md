**Warning: the current implementation is not absolutely secured against SQL injection: PreparedStatement will be implemented in the `develop` branch.**

What's so great about it?
-------------------------
00000000000000000000000000000000000000000000000000000000000000000000000000000000
* It is database-independant: you may fetch a model from a database and save it 
in another if that pleases you! Also, basic SQL is used, so it is compatible 
with pretty much any database supported by Xojo with tests on their way ;
* It is elegant: it implements closures for doing builder-like syntax, function 
parameters and name are consistent and exploit `ParamArray` and `Pair` ;
* It is fast and memory efficient: do not fear an overheap, ORM is nearly 
stateless and does not load unecessary information ;
* it is based on native class such as `RecordSet` and `Database` ;
* it is unit-tested and shall not break! 
* it is event-driven ;
* `ORM` and `QueryBuilder` inherit from `Control` and are fully qualified as 
such ;
* it is extensively documented right here on GitHub.

Quick tour of ORM internals
---------------------------
ORM is coded surprisingly simply. It has 4 internal state: `mData`, `mChanged`, 
`mAdd` and `mRemove`.
* `mData` contains fetched data matching the content of the database.
* `mChanged` contains the changes done by the user
* `mAdd` contains the added related models
* `mRemove` contains the removed related models

All other information are infered from these states.

Using ORM is very simple. They are designed to make programming efficient. For 
the following examples, two models will be defined: ModelUser and ModelGroup, 
both inheriting from ORM. Reading this section in order should prepare you for 
creating and using your own models.

User and Group models are available in the module for testing purposes and 
examples.

Contributing
------------
If you have ideas or patches to improve the ORM, please don't hesitate to get in 
touch with us. Send us a pull request or create a new issue right here on 
GitHub.
