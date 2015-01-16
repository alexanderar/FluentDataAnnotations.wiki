## Registration of FluentModelMetadataProvider

In order to use `FluentDataAnnotations`, `FluentModelMetadataProvider`needs to registered as current MVC `ModelMetadataProvider`:

     ModelMetadataProviders.Current = new FluentModelMetadataProvider(container);

`FluentModelMetadataProvider` constructor receives an instance of `IContainer`as an argument and uses it for registration and retrieval of fluent annotation classes for different models.

Default implementation of `IContainer` interface could be found in `SimpleContainer` class, but it could be easily implemented with a majority of IoC libraries.

Example:

    protected void Application_Start()
    {      
       var container = new SimpleContainer();

       container.Register<IFluentAnnotation<UserViewModel>, UserViewModelAnnotations>();

       ModelMetadataProviders.Current = new FluentModelMetadataProvider(container);
    }




