CherrySeed use internally a mechanism to set the fields of an entity. This mechanism use a transformation logic which transforms values from type string to the correct destination type. Many types are supported:

- Boolean/Nullable Boolean
- DateTime/Nullable DateTime
- Enum (as text or number)/Nullable Enum
- Guid/Nullable Guid
- Integer/Nullable Integer
- Double/Nullable Double
- Decimal/Nullable Decimal
- String

If you need further type transformations then you can extend CherrySeed easily. More info see [Custom Primary Key ID Generator](./Customization#custom-primary-key-id-generator)<todo>