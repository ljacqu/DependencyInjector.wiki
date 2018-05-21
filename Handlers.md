## Introduction
To allow customizable behavior, most behavior of the injector is provided by different _handlers_. The injector provides some default ones which are responsible for how the injector behaves by default. However, custom handlers may be added to the injector, and default handlers may be removed.

For example, when the injector is called with `injector.getSingleton(MyClass.class)`, it goes through the following chain of handlers:

1. Go through all **PreConstructHandlers**: These have the possibility to map the requested class to a child class and to perform some validation on the class name before anything is instantiated (e.g. the package).
1. Loop through each **InstantiationProvider** until the first one returns an _instantiation method_ for the class. An instantiation method knows how to create an object of the given class. In turn, the instantiation method tells the injector which classes it needs in order to create the class.
1. Each dependency of the instantiation method is passed through the **DependencyHandlers**. The first dependency handler that returns an object of the given type will be passed to the instantiation method.
1. Finally, the object is instantiated and the created object is run through all **PostConstructHandlers**. Such handlers can perform actions on the object (e.g. executing the `@PostConstruct` method) or they may return another object that should be returned from the injector instead (e.g. a proxy around the real object).

## Defining the injector's handlers
If you want to use the injector with its default behavior, you can simply use the following code:
```java
Injector injector = new InjectorBuilder()
   .addDefaultHandlers("root.package.of.project")
   .create();
```

To add additional handlers to the injector, you can use something like the code below:
```java
Injector injector = new InjectorBuilder()
   .addDefaultHandlers("root.package.of.project")
   .addHandlers(new CustomHandler(), new OtherCustomHandler())
   .create();
```
**The order is important.** If you add your custom handlers before the default ones, the injector will go through them first. If you add them after (as in the example above), the injector will first go through the default ones and then through yours.

### Defining handlers more flexibly
The `InjectorBuilder` class offers various methods e.g. if you want to remove specific default handlers while retaining the rest.
```java
List<Handler> handlers = InjectorBuilder
    .createDefaultHandlers("root.package.of.project");

// Remove all handlers of InstantiationProvidertype
handlers.removeIf(handler -> handler instanceof InstantiationProvider);

// Create injector with the modified handlers
Injector injector = new InjectorBuilder()
    .addHandlers(new CustomInstantiationHandler())
    .addHandlers(handlers)
    .create();
```

## Handler methods
Notice that all methods on the Handler interface are empty default methods. This allows you to only extend the methods you need. We now look at each method separately.

### resolve(ResolutionContext resolutionContext)
Called when an object is requested, before anything has been constructed yet. Handlers may remap the requested class to a child class by modifying the ResolutionContext that is passed in to it. This is also the ideal method to perform some validation that the requested class is indeed meant to pass through the injector (e.g. package validation).

If the handler is responsible for constructing the object, a `Resolution<?>` object is returned from the method, null otherwise (e.g. if the handler only handles a specific type or if the handler only performs validation).

Example: [SavedAnnotationsHandler](https://github.com/ljacqu/DependencyInjector/blob/master/injector/src/main/java/ch/jalu/injector/handlers/dependency/SavedAnnotationsHandler.java), matches if a dependency has an annotation for which it has a value

### postProcess(Object object, ResolutionContext context, Resolution<?> resolution)
This method is called _after_ the object has been created. PostConstruct handlers can perform actions on the fully constructed object, or return another object that will be returned from the injector instead (e.g. for wrapping it in a proxy).

Examples: [PostConstructMethodInvoker](https://github.com/ljacqu/DependencyInjector/blob/master/injector/src/main/java/ch/jalu/injector/handlers/postconstruct/PostConstructMethodInvoker.java), executes `@PostConstruct` methods; [ProfilePostConstructHandler](https://github.com/ljacqu/DependencyInjector/blob/master/injector/src/test/java/ch/jalu/injector/handlers/testimplementations/ProfilePostConstructHandler.java), wraps classes around a proxy when `@Profile` annotation is found. The latter class is in the test module and just serves as a demo!

### onAnnotation(Class<? extends Annotation> annotationType, Object object)
This method is called when `Injector#provide(Class, Object)` is invoked. By default it saves the given `Object` for the provided annotation class, cf. the previously mentioned [SavedAnnotationsHandler](https://github.com/ljacqu/DependencyInjector/blob/master/injector/src/main/java/ch/jalu/injector/handlers/dependency/SavedAnnotationsHandler.java).

### onProvider(Class<T> clazz, Provider<? extends T> provider)
When `Injector#registerProvider(Class, Provider)` is invoked, this method is called on the handlers. By default, the providers that are passed serve as custom instantiation type, see [ProviderHandler](https://github.com/ljacqu/DependencyInjector/blob/master/injector/src/main/java/ch/jalu/injector/handlers/instantiation/ProviderHandler.java).

### onProviderClass(Class<T> clazz, Class<Provider<? extends T>> providerClass)
This method is called on all handlers when `Injector#registerProvider(Class, Class)` is invoked.