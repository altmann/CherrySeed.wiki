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

The method GetEntityData() returns a list of objects of class EntityData. The class EntityData consists of a property EntityName. This property should match with the name of the entity class. How to have a match see [How to have a match](./Defining-Test-Data#how-to-have-a-match).

The property Objects defines as Dictionary the test data entries. The key of the dictionary is the field name, the value of the dictionary the corresponding field value.
 
var entityData = new EntityDataProvider.EntityData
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
                },

## Custom repository

Create a new class which inherits from interface IRepository. The method SaveEntity(object obj) create a new entry from a specific entity in the database. The method RemoveEntities(Type type) remove all entries from a specific entity in the database. <todo LoadEntity>