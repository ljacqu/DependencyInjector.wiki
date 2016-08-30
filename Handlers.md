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
List<Handler> handlers = InjectorBuilder.createDefaultHandlers("root.package.of.project");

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