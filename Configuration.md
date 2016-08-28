Create a CherrySeedConfiguration instance and initialize configuration via the constructor:

    var config = new CherrySeedConfiguration(cfg =>
    {
        // do here some configuration
    });

    // create the seeder instance
    var cherrySeeder = config.CreateSeeder();

    // seed the test data into the database
    cherrySeeder.Seed();

Once created a CherrySeedConfiguration instance can’t be changed or modified. 

There are two types of settings:
- Global settings are valid for all entities. 
- Entity specific settings overwrites global settings for a specific entity. More info see [Entity Settings](./Entity-Settings).