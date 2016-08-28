A repository is responsible for storing, clearing and loading test data of entities in the database. If Entity Framework or another O/R mapping framework is used is up to the repository. It is not mandatory to store the test data in a database, you can also store it at another place (file, memory, etc). 

## Existing Repositories

The Entity Framework repository is the only one which is available via Nuget. More info see [Custom Repository](./Customization#custom-repository).

## Custom Repositories

Implementing custom repositories is as easy as implementing custom data providers. More info see [Custom Repository](./Customization#custom-repository).

## Set Global Repository

You can set a global repository with the method `WithRepository(IRepository repository)` which is used globally for all entities.

    var config = new CherrySeedConfiguration(cfg =>
    {
        ...
        cfg.WithRepository(globalRepository);
        ...
    });

## Set Entity Specific Repository

It is also possible to override for a specific entity the global repository. For example one entity needs a special handling before inserting it to the database. More info see [Set Entity Specific Repository](./Entity-Settings#set-entity-specific-repository).