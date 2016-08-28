Metadata of each entity have to be defined, so that CherrySeed knows the entity and also knows which fields are primary keys, which fields are foreign keys which entity specific repositories should be used, etc. 

## Set Entity

First, you have to declare the entity via method `ForEntity<T>()`. With this setting CherrySeed knows that there is an entity of a specific type T in the test data. If you have multiple entities then you have multiple calls of `ForEntity<T>()`. 

Be careful, the order of the `ForEntity<T>()` calls is relevant. The seeding order is the same order like the order of the `ForEntity<T>()` settings. So if you have foreign keys the order is important. 

    var config = new CherrySeedConfiguration(cfg =>
    {
        ...
        // entity Address seeded before entity Person
        cfg.ForEntity<Address>();
        cfg.ForEntity<Person>();
    });

## Set Primary Key

If the entity has a primary key then you have to declare it. You do this with the method `WithPrimaryKey(Expression<Func<T, object>> primaryKeyExpression)`. 

    var config = new CherrySeedConfiguration(cfg =>
    {
        ...
        cfg.ForEntity<Person>()
            .WithPrimaryKey(e => e.Identification);
    });

To simplify this primary key setting CherrySeed uses some global conventions here. Field with Name 'Id', 'ID', '&lt;ClassName&gt;Id' or '&lt;ClassName&gt;ID' are automatically declared as primary keys. So an entity 'Person' with primary key 'PersonId' doesn’t need a `WithPrimaryKey(...)` call. You can also set some global custom conventions with method `WithDefaultPrimaryKeyNames(params string[] primaryKeyNames)`. 

    var config = new CherrySeedConfiguration(cfg =>
    {
        ...
        cfg.WithDefaultPrimaryKeyNames("Identification", "Prefix_{ClassName}_ID");
        ...
    });

## Set Reference (Foreign Key)

If the entity has a reference to another entity then you have to declare a foreign key. You do this with the method `WithReference(Expression<Func<T, object>> referenceExpression, Type referenceEntity)`. The first parameter declares a field as foreign key and the second parameter declares the type of the referenced entity. 

    var config = new CherrySeedConfiguration(cfg =>
    {
        ...
        cfg.ForEntity<Person>()
            .WithReference(e => e.AddressId, typeof(Address));
    });

Many O/R mapping frameworks support two ways to make references:
- Foreign Key Field: The foreign key field of entity A contains the primary key id of the referenced entity B. Typical datatypes of foreign key fields are integer, Guid or string. 
- Navigation Field: The navigation field of entity A contains a reference to the referenced entity B. The navigation field datatype is the class of the referenced entity B. 

CherrySeed support both ways and will handle it for you in the background. 

## Set Entity Name

You can use the method `HasEntityName(string entityName)` to set for a specific entity a custom entity name. More info see [How to have a match?](./Defining-Test-Data#how-to-have-a-match).

    var config = new CherrySeedConfiguration(cfg =>
    {
        ...
        cfg.ForEntity<Person>()
            .HasEntityName("MyCustomPerson");
    });

## Set Entity Specific Repository

It is possible to override for a specific entity the global repository. You do this with the method `WithRepository(IRepository repository)` by passing an instance of the repository. 

    var config = new CherrySeedConfiguration(cfg =>
    {
        ...
        cfg.ForEntity<Person>()
            .WithRepository(entitySpecificRepository);
    });

## Set Entity Specific Primary Key ID Generator

It is also possible to overwrite the global ID generator for a specific entity. To do that you have to call one of these methods:

- `WithPrimaryKeyIdGenerationInDatabase()`
- `WithPrimaryKeyIdGenerationInApplicationAsInteger(int startId = 1, int steps = 1)`
- `WithPrimaryKeyIdGenerationInApplicationAsGuid()`
- `WithCustomPrimaryKeyIdGenerationInApplication(IIdGenerator generator)`

The following lines of code shows how to set an integer primary key id generator for a specific entity. 

    var config = new CherrySeedConfiguration(cfg =>
    {
        ...
        cfg.ForEntity<Person>()
            .WithPrimaryKeyIdGenerationInApplicationAsInteger();
    });

More info about primary key generators and these different methods see [Primary Key ID Generation](./Primary-Key-ID-Generation).