In order to use `FluentDataAnnotations`, `FluentModelMetadataProvider`needs to be registered as active MVC `ModelMetadataProvider` inside `Application_Start` method:


    protected void Application_Start()
    { 
       //... some code ...

       ModelMetadataProviders.Current = new FluentModelMetadataProvider(container);
    }

`FluentModelMetadataProvider` constructor receives an instance of `IContainer`as an argument and uses it for registration and retrieval of annotation classes for different models.

`SimpleContainer` class provides a simple implementation of `IContainer` interface, but the interface intended to be implemented by adapting containers of exiting IoC libraries. An example of such implementation could be found at `SimpleInjectorAdapter` class from `FluentDataAnnotations.SimpleInjectorAdapter` project which relies on container of [SimpleInjector](https://simpleinjector.org/index.html) IoC library. 

Registration of annotation classes done by registering `IFluentAnnotation<T>` (where T is a type of specific model) and annotation class (the one that extends `FluentDataAnnotation<T>`):

     container.Register<IFluentAnnotation<UserViewModel>, UserViewModelAnnotations>();

Full example:

    protected void Application_Start()
    {      
       var container = new SimpleContainer();
       
       /*
        * Registration of UserViewModelAnnotations
        * that contains annotations for UserViewModel class:
        */
       container.Register<IFluentAnnotation<UserViewModel>, UserViewModelAnnotations>();

       ModelMetadataProviders.Current = new FluentModelMetadataProvider(container);
    }
