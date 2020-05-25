# Changelog

All notable changes to this project will be documented in this file.
The format is based on Keep a Changelog, and this project adheres to Semantic Versioning

## [Unreleased](https://github.com/LuccasGianesini/solari/tree/develop)
### Added
* `CallistoOperationExtensions` class
* FluntValidation version 8.6.2
* Validators for the `ICallistoOperation<T>`
* `PreExecutionCheck<T>` method at `CallistoOperationHelper`
* Per `ICallistoOperation<T>` factories.

### Changed
* Renamed `DefaultCallistoInsert<T>` to `DefaultCallistoInsertOne<T>`
* Callisto conventions are now only applied on classes that implement `IDocumentRoot` or `IDocumentNode` interfaces.

### Removed
* `NullOperationInstanceMessage` method at `CallistoOperationHelper` 
* `NullDefinitionMessage` method at `CallistoOperationHelper`
* `ÌCallistoOperationFactory` interface
* Unnecessary methods and properties from `ICallistoOperation<T>`


## [1.10.0]() - 2020-05-14

### Added
* Loki grpc serilog sink in Titan.
* `LokiLabelProvider` in Titan.

### Changed
* `ToLowerInvariant()` to `ToUpperInvariant()` in `TitanLibHelper.GetLogLevel()`.
* `ToLowerInvariant()` to `ToUpperInvariant()` in GraylogOptions class methods `GetMessageIdGeneratorType()` and `GetTransportType()`.
* Bump Microsoft.Extensions.Configuration from 3.1.3 to 3.1.4
* Bump Microsoft.Extensions.DependencyInjection from 3.1.3 to 3.1.4
* Bump NSwag.AspNetCore from 13.4.2 to 13.5.0
* Bump AspNetCore.HealthChecks.UI from 3.1.1-preview4 to 3.1.1-preview6
* Bump Microsoft.Extensions.Options from 3.1.3 to 3.1.4
* Bump Microsoft.Extensions.Options.ConfigurationExtensions from 3.1.3 to 3.1.4.
* Bump AspNetCore.HealthChecks.Publisher.Prometheus from 3.1.1 to 3.1.3.
* Bump Microsoft.Extensions.Configuration.Binder from 3.1.3 to 3.1.4.
* Bump Microsoft.Extensions.Caching.Abstractions from 3.1.3 to 3.1.4.
* Bump Microsoft.Extensions.Hosting from 3.1.3 to 3.1.4.
* Bump Microsoft.Extensions.Http from 3.1.3 to 3.1.4.
* Bump Microsoft.Extensions.Http.Polly from 3.1.3 to 3.1.4.
* Bump Microsoft.Extensions.Logging.Abstractions from 3.1.3 to 3.1.4.
* Bump Microsoft.NET.Test.Sdk from 16.6.0 from 16.6.1.

### Removed
* Seq Serilog sink.
* Greylog Serilog sink.
* Seq metrics publisher.