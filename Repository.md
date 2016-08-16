A repository is responsible for storing, clearing and loading test data of entities in the database. If Entity Framework or another O/R mapping framework is used is up to the repository. It is not mandatory to store the test data in a database, you can also store it at another place (file, memory, etc). 

## Existing Repositories
The Entity Framework repository is the only one which is available via Nuget. More info see <todo>

## Custom Repositories
Implementing custom repositories is as easy as implementing custom data providers. More info see <todo>

## Set Global Repository
You can set a global repository via the Property “DefaultRepository” which is used globally for all entities. Some repositories use an extension method to make it more natural setting the global repository. For example the Entity Framework Repository provide the extension method UseEfRepository(...) for setting up the repository. 

## Set Entity Specific Repository
It is also possible to override for a specific entity the global repository. For example one entity needs a special handling before inserting it to the database. <todo for example asp.net identity repository> More info see section Entity Settings. 