If you are familiar with dependency injection and injectors and want to know notable differences about this implementation (particularly in regards to the JSR-330 standard), then read on...

## How it works — quick recap

Classes whose dependencies can be injected are denoted with the `@Inject` annotation. So, for example:

```java
public class SampleClass {
  @Inject
  public SampleClass(UserService userService, PermissionsManager permissionsManager) {
    // do something with the parameters
  }
}
```

Then, when calling `injector.newInstance(SampleClass.class)`, the injector looks for members with `@Inject` (i.e. `UserService`, `PermissionsManager`) and supplies them. Either it has already instantiated these classes and just passes the instance, or it will instantiate these dependencies as well, using the same principle again (find what is annotated with `@Inject` and try to supply them).

## Injection methods

By default, the injector supports three ways to instantiate a given class.

### Constructor injection
As seen above with `SampleClass`, a constructor can be annotated with `@Inject`, telling the injector to invoke this constructor with the given dependencies. There may be multiple constructors, but only one with `@Inject`. The inject constructor may have any visibility (including `private`).

### Field injection
Alternatively, the fields of a class that should be injected can be annotated with `@Inject`:

```java
public class SampleClass {
  @Inject
  private UserService userService;
  @Inject
  private PermissionsManager permissionsManager;
}
```

Field injection requires that the class have a no-arguments constructor of any visibility (including `private`). The fields to inject may have any visibility. There may be other fields without `@Inject`; they will simply be ignored by the injector.

### Instantiation fallback

As a fallback to make things running smoothly and avoid unnecessary empty constructors with `@Inject`, the injector also instantiates classes that have a no-arg constructor and no `@Inject` fields. :warning: Unlike the injection methods, the constructor must be public for this fallback!

### Method injection

:warning: Not supported.

## Scopes

The injector supports two scopes. :warning: Unlike the JSR-330 standard, the scope defaults to singleton.

### Singleton

When classes are instantiated in singleton scope, the injector keeps track of the instance and will always re-use it. You can get instances in the singleton scope using the `Injector#getSingleton(Class)` method. In other words, invoking `injector.getSingleton(Service.class)` multiple times will always return the same instance of `Service`.

### Request

The method `Injector#newInstance(Class)` creates a new instance of the given class for each call. It does not keep track of the instance, i.e. it creates a new instance, returns it and forgets about it, every time the method is called.

:warning: Note that all dependencies passed to the class are in singleton scope, e.g. calling `injector.newInstance(SampleClass.class)` repeatedly will always return a new instance of SampleClass, but it will always receive the same `UserService` and `PermissionsManager` instance as dependency.


## Providing custom instances

You may want to provide some instances to the injector, e.g. classes you want to instantiate manually or certain parameter values, such as a `File` for your application's data folder. This can be done in two ways.

### Registering an instance for a class

After creating an `Injector` instance, you can register an instance for the given class:

```java
DataSource ds = initializeDataSource();
injector.register(DataSource.class, ds);
```

The registered instances will be passed on to any classes with such dependencies. :warning: For dependencies on interfaces, it is important to provide an instance this way because the injector cannot deal with superclasses by default. So e.g. if DataSource is an interface, it _must_ be provided explicitly to the injector as it won't be able to create a DataSource instance on its own.

### Denote values by annotations

Instances/values can also be identified with an annotation. This is the better approach for general classes or values (e.g. config values, environment properties) and allows us to distinguish multiple implementations of the same class (e.g. `File`) even in singleton scope:

```java
@Retention(RUNTIME) // Do not forget to set retention to RUNTIME
public @interface DataFolder {
}
```

A class which wants to get this `@DataFolder` value as a dependency then also specifies the annotation either on the field or on the constructor parameter:

```java
public class FolderManager {
   @Inject
   @DataFolder
   private File dataFolder;
   
   // Alternatively:
   // @Inject
   // public FolderManager(@DataFolder File dataFolder) { }
}
```

Register a value for an annotation by doing the following:

```java
injector.provide(DataFolder.class, new File("/data"));
FolderManager folderManager = injector.get(FolderManager.class);
```

See the injector interface for further methods it offers.

### @Qualifier, @Named

:warning: Not supported—create a custom annotation or implement your own `Handler`.