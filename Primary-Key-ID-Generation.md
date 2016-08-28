In the test data human-readable primary key IDs are used. During the seeding process these human-readable primary key IDs are not inserted into the database. Instead CherrySeed using an build-in logic to set primary keys. 

Commonly O/R mapping frameworks supports two ways to generate primary key IDs:
- ID Generation in Database (Database is responsible to generate valid primary key IDs)
- ID Generation in Application (Application is responsible to generate valid primary key IDs)

Both ways are supported in CherrySeed, so it is up to you to choose one way.  

## Existing ID Generators

### ID Generation in Database

The database generates primary key IDs. This is globally the default behaviour. 

### ID Generation in Application

CherrySeed replaces the human-readable IDs which are defined in the test data with auto-generated primary key IDs. The following ID generators are supported:
- Integer ID Generator: `WithPrimaryKeyIdGenerationInApplicationAsInteger(int startId = 1, int steps = 1)`
- Guid ID Generator: `WithPrimaryKeyIdGenerationInApplicationAsGuid()`
- String ID Generator: `WithPrimaryKeyIdGenerationInApplicationAsString(string prefix = "", int startId = 1, int steps = 1)`

## Custom ID Generators

If you need another ID generator then you can create a custom one. More info see [Extensions](./Extensions). You set a custom ID generator with method `WithCustomPrimaryKeyIdGenerationInApplication(IIdGenerator generator)`.

## Set Global ID Generator

A global primary key ID generator is set with the above described methods. For example to to setup integer id generator globally you have to write these lines of code:

    var config = new CherrySeedConfiguration(cfg =>
    {
        ...
        cfg.WithPrimaryKeyIdGenerationInApplicationAsInteger();
    });

## Set Entity Specific ID Generator

To override for a specific entity the global ID generator, see [Set Entity Specific Primary Key ID Generator](./Entity-Settings#set-entity-specific-primary-key-id-generator)