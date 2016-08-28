A data provider defines the way how to load and define test data. If test data comes from a csv/json/xml file or is declared directly in C# code is up to the data provider. 

## Existing Data Providers
Until now the CSV data provider is the only one which is available via NuGet. More info see [CSV Data Provider](./CSV-Data-Provider).

## Custom Data Providers
Implementing a custom data provider is easy. More info see [Custom Data Provider](./Customization#custom-data-provider).

## Set Global Data Provider
You can set a global data provider with method `WithDataProvider(IDataProvider dataProvider)` which is used globally for all entities. CherrySeed doesn’t support entity specific data provider. 

    var config = new CherrySeedConfiguration(cfg =>
    {
        ...
        cfg.WithDataProvider(dataProvider);
        ...
    });