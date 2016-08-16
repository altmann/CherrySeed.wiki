CherrySeed use internally a transformation mechanism to set the values of an entity. So CherrySeed needs a transformation logic between string and the destination type. For doing that some common types are already supported:
- Boolean
- DateTime
- Enum (as text or number)
- Guid
- Integer
- Double
- Decimal
- String

If you need a further type transformation then you can extend CherrySeed easily. You only have to create a class which inherits from ITypeTransformation, implement the method Transform and register this new transformation class via property “TypeTransformations”. 
