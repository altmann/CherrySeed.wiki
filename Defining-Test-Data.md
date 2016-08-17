Defining test data is up to the data provider. So if you use the CSV data provider then you have to follow the rules of this data provider and define the test data in CSV. 
But there are some rules which are valid für all data providers:

## Define Entity and their Fields
No matter what test data format is used you have to set the entity name, the entity field names and the entity field values. 
For example the CSV Data provider set the entity name via CSV file name, the entity field names via first row of CSV and the entity field values via second to x rows of CSV. 

### How to have an match?
The entity name in the test data should match with the entity class name. There are three ways to have a match:
Entity name in the test data should match with the full name of the entity class. The full name of a class is the fully qualified name of the class, including its namespace but not its assembly. (e.g. “MyNamespace.MyEntityClass”)
Entity name in the test data should match with the name of the entity class. (e.g. “MyEntityClass”)
Entity name in the test data should match with the entity name which is set via entity specific setting HasEntityName(...)
The field name of an entity in the test data should match exactly with the the field name of the entity class. 
## Define Primary Keys
You also have to define primary key ids in the test data. It is recommended to use human-readable ids like “1”, “2”, “3” or “Person1”, “Person2”, “Person3” because you have to use these ids to setup references between entities. 
## Define References (=Foreign Keys)
Defining references between entities is also possible. Here you have a field on an entity which is a foreign key and in which you have to insert the primary key id of another entity. During the seeding process these entity references are resolved automatically. 