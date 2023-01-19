**Internal** notes for the upcoming major version of the injector. Focus is a more unified storage/identification of singletons and to make the injector aware of a bean's superclasses, such that `@Inject private SomeInterface someInterface` can be handled by the injector if it knows about `SomeInterfaceImpl`.
Furthermore, @Named and @Qualifier annotations should be supported out of the box. For this, various decisions have to be made as JSR-330 leaves a lot open to interpretation and we don't want to explode the scope of this simple injector.

# @Named and @Qualifier
Goals:
- allow retrieval of singletons by `String` name
- pick up @Named on class declarations
- pick up @Qualifier annotations on class declarations

By default:
- match @Qualifier annotations by type only (i.e. do not consider any of its values)
  - Exception: @Named
  - Long-term goal to make it somewhat easy to provide either special handling for _some_ qualifier annotations or to offer an impl that generically checks all @Qualifier values by reflection. Not sure we want to encourage this, though.
- do not provide a default name for singletons but make it easy to have it
- throw if multiple beans have the same name
  - this is why I don't think we should have a fallback name by default -> retrieval by Class anyway better
  - name unique across all types
- throw if multiple qualifier annotations are used
  - ~~also if a subclass has some qualifier and the parent class has one~~
- qualifiers are not inherited, i.e. when a class is being looked at, the qualifier only counts for that class exactly
  - By default, disallow (or ignore) qualifiers on interfaces & abstract classes
- if a qualifier is specified at an injection point but never declared on a class, throw an error

## API design
- `Identification` (or Guice calls it `Key` I think) object to identify a singleton -> open for extension
  - Need to ensure that our matching @Qualifier by type only can still be extended, so also by the front-facing Injector methods
- How to register an object that has @Qualifier information?
  - Probably low-prio and not really needed?

# Awareness of super types
- Keep a separate type store with type information
- Exclude some common interfaces/types for less noise? In the sense of `Serializable`, `Object`
- Idea to have an optional mechanism that scans a package for all classes so that interfaces are immediately resolved if they only have one impl (à la Spring `@Autowired`)
  - requires org.reflections dependency -> _exclude_ or include by default in the project?
  - drop injector-extra module?

# Test runner/extension
- Goal would be to drop this. Maybe provide a util class instead that sets things up without needing JUnit as dependency.
- More analysis of how AuthMe uses the runner currently is needed to find a suitable replacement. Assumption is only AuthMe uses this.

Possible idea:
- Register all mocks on the injector
- Functionality to inject dependencies into a given object; throws if some unavailable
  - Would also run `@PostConstruct` methods
- This combined in a util (in AuthMe) would seal the deal?

# Other concerns / Future ideas
- More awareness of generic types (distinguish `Service<A>` from `Service<B>` out of the box)
  - Ideally use JavaTypeResolver
- `@Primary` like Spring? Probably exceeds our desired scope
- Maintain ability to instantiate classes without `@Inject` with no-args constructor
  - Configurable to disable?
- Annotation that injects a newly created logger or config
  - Probably not out of the box, but easily extendable mechanism that picks up on special annotations would be cool
- Custom scopes
  - Ability to create "request-scope" instances with other request scope dependencies
  - Define custom scope at injection point? And/or on class?