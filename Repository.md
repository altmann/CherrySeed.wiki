A repository is responsible for storing and clearing test data of entities in the database. But it is not mandatory to store the test data in a database, you can also store it at another place (file, memory, etc), it is up to the repository implementation. 

## Existing Repositories
Until now the Entity Framework Repository is the only one which is available via Nuget. <todo> konfiguration, ...
Custom Repositories
Implementing custom repositories is as easy as implementing custom data providers. Create a new class which inherits from interface IRepository. The method SaveEntity(object obj) create a new entry from a specific entity in the database. The method RemoveEntities(Type type) remove all entries from a specific entity in the database. <todo LoadEntity>
## Set Global Repository
You can set a global repository via the Property “DefaultRepository” which is used globally for all entities. Some repositories use an extension method to make it more natural setting the global repository. For example the Entity Framework Repository provide the extension method UseEfRepository(...) for setting up the repository. 
## Set Entity Specific Repository
It is also possible to override for a specific entity the global repository. For example one entity needs a special handling before inserting it to the database. <todo for example asp.net identity repository> More info see section Entity Settings. 