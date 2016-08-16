## Clear Before Seed
Before seeding the test data into the database it removes all entries from all entities in the database. You can disable this default behaviour by setting property “IsClearBeforeSeedingEnabled” to false. <todo now its a method>
## Logging
There is a property “AfterTransformation” which can be used as extension point to enable custom logging. 
