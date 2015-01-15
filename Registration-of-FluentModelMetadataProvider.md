## Registration of FluentModelMetadataProvider

In order to use `FluentDataAnnotations`, `FluentModelMetadataProvider`needs to registered as current MVC `ModelMetadataProvider`:

     ModelMetadataProviders.Current = new FluentModelMetadataProvider(container);

`FluentModelMetadataProvider` constructor receives an instance of `IContainer`as an argument and uses it for getting registered fluent annotation classes for different models.

IContainer interface could be easily mapped to the most of the IoC libraries

