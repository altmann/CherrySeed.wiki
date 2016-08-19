CherrySeed is built from scratch with one architecture objective - customization and extensibility. So it is possible to create your own custom data providers, repositories, primary key ID generators, etc. 

## Custom Data Provider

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

## Custom Repository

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

Method `Generate()` should return an unique identifier. It is up to the implementation which datatype is returned. To set your self-created ID generator globally see [Set Global ID Generator](./Primary-Key-ID-Generation#set-global-id-generator) or to set it entity-specific see [Set Entity Specific ID Generator](./Entity-Settings#set-entity-specific-primary-key-id-generator).

## Custom Type Transformations

To create a custom type transformation you have to create a class which inherits from `ITypeTransformation`. Method `Transform(Type type, string str)` is responsible to transform NOT nullable values. On the other side method `TransformNullable(Type type, string str)` is responsible to transform nullable values. 

    public class CustomTypeTransformation: ITypeTransformation
    {
        public object Transform(Type type, string str)
        {
            // do here some magic transformations
        }

        public object TransformNullable(Type type, string str)
        {
            // do here some magic transformations
        }
    }

At the end you have to register this custom type transformation with method `AddTypeTransformation(Type type, ITypeTransformation transformation)`. With this registration CherrySeed knows this custom type transformation and use it automatically if the destination type is the registered type. 

    var config = new CherrySeedConfiguration(cfg =>
    {
        cfg.AddTypeTransformation(typeof(customType), new CustomTypeTransformation());
        ...
    });
                
It is also possible to override build-in type transformations. For example to override the type transformation of type string you have to configure CherrySeed in the following way:

    var config = new CherrySeedConfiguration(cfg =>
    {
        cfg.AddTypeTransformation(typeof(string), new MySpecialStringTransformation());
        ...
    });