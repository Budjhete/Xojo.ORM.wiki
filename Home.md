**Warning: the current implementation is not absolutely secured against SQL injection: PreparedStatement will be implemented in the `develop` branch.**

Quick tour of ORM internals
---------------------------
ORM is coded surprisingly simply. It has 4 internal state: `mData`, `mChanged`, 
`mAdd` and `mRemove`.
* `mData` contains fetched data matching the content of the database.
* `mChanged` contains the changes done by the user
* `mAdd` contains the added related models
* `mRemove` contains the removed related models

All other information are infered from these states.

Using `ORM` is very simple. They are designed to make programming efficient. For 
the following examples, two models will be defined: `ModelUser` and 
`ModelGroup`, both inheriting from `ORM`. Reading this section in order should 
prepare you for creating and using your own models.

`User` and `Group` models are providen in the module for testing purposes and 
examples.

Contributing
------------
If you have ideas or patches to improve the ORM, please don't hesitate to get in 
touch with us. Send us a pull request or create a new issue right here on 
GitHub.
