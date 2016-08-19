How to load and define test data is up to the data provider. So if you use the CSV data provider then you have to follow the rules of this data provider and define the test data in CSV. 
But there are some rules which are valid für all data providers:

## Define Entity and their Fields
No matter what test data format is used you have to set the entity name, the entity field names and the entity field values. 
For example the CSV Data provider set the entity name via CSV file name, the entity field names via first row of CSV and the entity field values via second to x rows of CSV. 

### How to have a match?
The entity name in the test data should match with the entity class name. There are three ways to have a match:

- Entity name in the test data match with the full name of the entity class. The full name of a class is the fully qualified name of the class, including its namespace but not its assembly (e.g. `MyNamespace.MyEntityClass`).

- Entity name in the test data match with the name of the entity class (e.g. `MyEntityClass`).

- Entity name in the test data match with the entity name which is set via entity specific setting `HasEntityName(string entityName)`. 

| Entity Name in Test Data  | C# Code | Entity Settings | Match (yes/no) |
| ------------------------- | ------- |-----------------|----------------|
| Domain.Entities.Person | `public class Person { }` in namespace `Domain.Entities` |  | yes |
| Person                 | `public class Person { }` in namespace `Domain.Entities` |  | yes |
| MyPerson               | `public class Person { }` in namespace `Domain.Entities` |  | no  |
| MyPerson               | `public class Person { }` in namespace `Domain.Entities` | `HasEntityName("MyPerson")` | yes |

The field name of an entity in the test data should match exactly with the the field name of the entity class. There is no intelligent logic behind. 

### Handling null and Empty String

Often an entity consists of nullable fields, for example `Nullable<int>`. To set a nullable field to null you have to keep it empty. CherrySeed recognice that the field is empty and replace it with a real null value during the seeding process. 

To set a string field to empty you have to write the constant `$EMPTY$`. With this constant CherrySeed knows that you mean an empty string and replace this constant with a real empty string. If you want to change this constant globally to another one then you can do it with the method `WithEmptyStringMarker(string marker)`.

    var config = new CherrySeedConfiguration(cfg =>
    {
        cfg.WithEmptyStringMarker("%MyCustomEmptyString%");
        ...
    });

## Define Primary Keys
You also have to define primary key IDs in the test data. As primary key ID you don't have to use "1", "2", "3". Instead you can use human-readable IDs like "Person1", "Person2", "Person3" or "Vincent Masuka", "Debra Morgan", "Jesse Katsopolis". These human-readable IDs are replaced to valid primary key IDs during the seeding process. It is a big advantage to have these humand-readable IDs because you have to use these IDs to setup references between entities. 

## Define References (=Foreign Keys)
Defining references between entities is also possible. Here you have a field on an entity which is a foreign key and in which you have to insert the human-readable primary key ID of another entity. During the seeding process these entity references are resolved automatically. 