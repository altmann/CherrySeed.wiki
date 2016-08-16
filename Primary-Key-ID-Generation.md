In the test data human-readable primary key ids are used. During the seeding process these human-readable primary key ids are not inserted into the database. Instead CherrySeed replaces this human-readable ids with auto-generated primary key ids. Two mechanism to generate primary key ids are supported:
* ID Generation via database
* ID Generation via application

## Existing ID Generators

### Id generation via database
The database generates primary key ids. This is globally the default behaviour. 

### Integer/Guid/String Id generation via application
CherrySeed generates primary key ids. Integer, Guid and String id generation is build-in. 

## Custom ID Generators
If you need another id generator then you can also create a custom id generator. <todo see info extension>. You can set a custom ID Generator with the method <todo>

## Set Global ID Generator
With the methods <todo> you can change the global ID generation mechanism.

## Set Entity Specific ID Generator
It is possible to override for a specific entity the global id generator. <todo more info see Entity Settings topic>