## Description

This extension is a repository for CherrySeed which use Entity Framework as O/R mapping framework. 

## Install

Install Entity Framework Repository via [NuGet}(https://www.nuget.org/packages/CherrySeed.DataProviders.Csv/). 

## How To Use It

Here is a code block which initiate an instance of EfRepository and set this repository globally. You have to pass a delegate via constructor which create a DbContext. More info see [Set Global Repository](./Repository#set-global-repository) and [Set Entity Specific Repository](./Entity-Settings#set-entity-specific-repository).

    var efRepository = new EfRepository(() => new ApplicationDbContext());

    var config = new CherrySeedConfiguration(cfg =>
    {
        ...
        cfg.WithRepository(efRepository);
        ...
    });

## Changelog

### v1.0.1

- Initial version