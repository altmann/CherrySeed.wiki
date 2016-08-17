CherrySeed is built from scratch with one architecture objective - customization and extensibility. So it is possible to create your own custom data providers, repositories, primary key ID generators, etc. 

## Custom Data Providers

Implementing a custom data provider is easy. Create a class which inherits from `IDataProvider`. 

    public class MyCustomDataProvider : IDataProvider
    {
        public List<EntityData> GetEntityData()
        {
             ...
        }
    }

Method `GetEntityData()` returns a list of objects of class `EntityData`. The class `EntityData` consists of a property `EntityName`. This property should match with the name of the entity class. [How to have a match](./Defining-Test-Data#how-to-have-a-match).

Property `Objects` defines test data as `Dictionary<string, string>`. The key of the dictionary contains the field name, the value of the dictionary contains the corresponding field value.
 
    var entityData = new EntityData
    {
        EntityName = "MyNamespace.MyEntity",
        Objects = new List<Dictionary<string, string>>
        {
            new Dictionary<string, string>
            {
                { "Id", "1" },
                { "Name", "Michael" },
                { "Date", "2016-01-01" },
                { "IsEnabled", "true" }
            }
        }
    };

To set your self-created data provider globally see [Set Global Data Provider](./Data-Provider#set-global-data-provider).

## Custom repository

Create a new class which inherits from interface IRepository. 

    public class MyCustomRepository : IRepository
    {
        public void SaveEntity(object obj)
        { ... }

        public void RemoveEntities(Type type)
        { ... }

        public object LoadEntity(Type type, object id)
        { ... }
    }

Method `SaveEntity(object obj)` creates a new entry from a specific entity in the database. Method `RemoveEntities(Type type)` removes all entries from a specific entity in the database. Parameter `type` is the entity class. Method `LoadEntity(Type type, object id)` loads a specific entry of a specific entity from the database. Parameter `type` is the entity class and parameter `id` is the primary key id. 

To set your self-created repository globally see [Set Global Repository](./Repository#set-global-repository) or to set it entity-specific see [Set Entity Specific Repository](./Repository#set-entity-specific-repository).

## Custom Primary Key ID Generator

Create a new class which inherits from `IPrimaryKeyIdGenerator`.

    public class MyCustomIdGenerator : IPrimaryKeyIdGenerator
    {
        public object Generate()
        { ... }
    }

Method `Generate()` should return an unique identifier. It is up to the implementation which datatype is returned. To set your self-created ID generator globally see [Set Global ID Generator](./Primary-Key-ID-Generation#set-global-id-generator) or to set it entity-specific see [Set Entity Specific ID Generator](./Entity-Settings#Set Entity Specific Primary Key ID Generator).