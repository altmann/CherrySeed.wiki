# How do I use CherrySeed?
CherrySeed require four things to work properly:
- Entity Class
- Test Data
- Data Provider
- Repository

## Entity Class
The entity class defines entity name and entity field names. Commonly you don’t have to create this entity class specifically for CherrySeed because you already use it in your application. 

    public class Person
    {
        public string Name { get; set; }
        public DateTime Birthdate { get; set; }
    }

## Test Data
Test data is the data which is inserted into the database. For example the entity Person with Name “Julia” and Birthdate 1990/01/01. This is your main work to create valid and good test data. <todo link>

## Data Provider
The data provider defines the way how to load and define test data. If test data comes from a csv/json/xml file or is declared directly in C# code is up to the data provider. <todo link>

## Repository
The repository is responsible for storing test data in the database. If Entity Framework, Hibernate or another O/R mapping framework is used is up to the repository. <todo link>