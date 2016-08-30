## Introduction
To allow customizable behavior, most behavior of the injector is provided by different types of _handlers_. The injector provides some default ones which are responsible for how the injector behaves by default. However, custom handlers may be added to the injector, and default handlers may be removed.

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
Iterator<Handler> iterator = handlers.iterator();
while (iterator.hasNext()) {
	if (iterator.next() instanceof InstantiationProvider) {
		iterator.remove();
	}
}

// Create injector with the modified handlers
Injector injector = new InjectorBuilder()
    .addHandlers(new CustomInstantiationHandler())
    .addHandlers(handlers)
    .create();
```

## Handler types
All handlers must extend a known child interface. We now look at each child interface.

### PreConstructHandler
Called when a class' object is requested, before anything has been constructed yet. The handler may remap the requested class to a child class and perform some validation that the requested class is indeed meant to pass through the injector (e.g. package validation).

Example: [PreConstructPackageValidator](https://github.com/ljacqu/DependencyInjector/blob/master/src/main/java/ch/jalu/injector/handlers/preconstruct/PreConstructPackageValidator.java), validates that the requested class is in the project's package

### PostConstructHandler
Handlers of this type are called _after_ the object has been created. PostConstruct handlers can perform actions on the fully constructed object, or return another object that will be returned from the injector instead.

Examples: [PostConstructMethodInvoker](https://github.com/ljacqu/DependencyInjector/blob/master/src/main/java/ch/jalu/injector/handlers/postconstruct/PostConstructMethodInvoker.java), executes `@PostConstruct` methods; [ProfilePostConstructHandler](https://github.com/ljacqu/DependencyInjector/blob/master/src/test/java/ch/jalu/injector/handlers/testimplementations/ProfilePostConstructHandler.java), wraps classes around a proxy when `@Profile` annotation is found. The latter class is in the test module and just serves as a demo!

### InstantiationProvider
Instantiation providers return an [Instantiation](https://github.com/ljacqu/DependencyInjector/blob/master/src/main/java/ch/jalu/injector/handlers/instantiation/Instantiation.java) object for the given class when possible, which tells the injector which objects it must pass to it so it can create an object of the given class.

Example: [FieldInjectionProvider](https://github.com/ljacqu/DependencyInjector/blob/master/src/main/java/ch/jalu/injector/handlers/instantiation/FieldInjectionProvider.java), provides an Instantiation object for classes that use field injection.

### DependencyHandler
Instantiation objects declare dependencies that they need to have to be able to instantiate the object. Each dependency is passed to the dependency handlers, which may return an object to be used.

Example: [AllInstancesAnnotationHandler](https://github.com/ljacqu/DependencyInjector/blob/master/src/main/java/ch/jalu/injector/handlers/dependency/AllInstancesAnnotationHandler.java), which allows things like `@AllInstances List<ParentClass>` to be injected with all known implementations of `ParentClass`. (Not included as default handler due to dependency on the _reflections_ project.)

### AnnotationValueHandler
AnnotationValueHandlers are called when `Injector#provide(Class, Object)` is invoked. By default it saves the given `Object` for the provided annotation class, cf. [SavedAnnotationsHandler](https://github.com/ljacqu/DependencyInjector/blob/master/src/main/java/ch/jalu/injector/handlers/dependency/SavedAnnotationsHandler.java).

### ProviderHandler
Handlers of this type are called when `Injector#registerProvider(Class, Provider)` or `Injector#registerProvider(Class, Class)` is called. By default, the providers that are passed serve as custom instantiation type, see [ProviderHandlerImpl](https://github.com/ljacqu/DependencyInjector/blob/master/src/main/java/ch/jalu/injector/handlers/provider/ProviderHandlerImpl.java).