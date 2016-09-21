## Description

This extension is a data provider for CherrySeed which defines and loads test data from Gherkin files. 

## Installation

Install Gherkin Data Provider via [NuGet](https://www.nuget.org/packages/CherrySeed.DataProviders.Gherkin/). 

## Defining Test Data

todo - this is the text from csv

You have to define one CSV file per entity. The name of the CSV file have to match with the entity name. [How to Have a Match?](./Defining-Test-Data#how-to-have-a-match) For example the CSV file name is 'Person.csv' and the entity class name is 'Person'.

Within the CSV file the entity fields have to be defined in the first row. All the test data have to be defined starting second row. 

## Configuration

todo - this is the text from csv

This extension provide some configurations which can set via class `CsvDataProviderConfiguration`:

| Setting Name  | Description | Default Value | Example |
| ------------------------- | ------- |-----------------|----------------|
| `FolderPath` | Folder path containing CSV files |  | `"C:\Temp\TestData\"` |
| `CsvFilePaths` | List of CSV file paths |  | `"C:\Temp\TestData\Person.csv"` |
| `Delimiter` | Delimiter separating values in CSV files | `";"` | `","` |

## How To Use It

todo - this is the text from csv

This code block initiates a CSV data provider and sets it globally in CherrySeed. 

    var csvDataProviderConfiguration = new CsvDataProviderConfiguration() 
    {
        FolderPath = "C:\Temp\TestData\",
        Delimiter = ","
    };

    var csvDataProvider = new CsvDataProvider();

    var config = new CherrySeedConfiguration(cfg =>
    {
        ...
        cfg.WithDataProvider(csvDataProvider);
        ...
    });

## Changelog

### v1.0.0

- Initial version