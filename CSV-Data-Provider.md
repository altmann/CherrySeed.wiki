## Description

This extension is a data provider for CherrySeed which defines and loads test data from CSV files. 

## Install

Install CSV Data Provider via [NuGet](https://www.nuget.org/packages/CherrySeed.DataProviders.Csv/). 

## How To Define Test Data

You have to define one CSV file per entity. The name of the CSV file should match with the entity name. [How to have a match?](./Defining-Test-Data#how-to-have-a-match) For example the CSV file name is 'Person.csv' and the entity class name is 'Person'.

Within the CSV file the entity fields have to be defined in the first row. All the test data have to be defined starting second row. 

## How To Configure It

This extension provide some configurations which can set via class `CsvDataProviderConfiguration`:

| Setting Name  | Description | Default Value | Example |
| ------------------------- | ------- |-----------------|----------------|
| `FolderPath` | Folder path which contains CSV files |  | `"C:\Temp\TestData\"` |
| `CsvFilePaths` | List of CSV file paths |  | `"C:\Temp\TestData\Person.csv"` |
| `Delimiter` | Delimiter which separates values in CSV file | `";"` | `","` |

## How To Use It

Here is a code block which initiate a CSV data provider and set it globally in CherrySeed. 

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

### v1.0.1

- Initial version