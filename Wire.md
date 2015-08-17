Wire is used to mark individual fields or whole classes for wiring. Wiring is performed on each system during initialization. In addition to this, arbitrary objects can be wired using the `wire(Object` and `unwire(Object)` methods of engine. WireResolver implementations are used to perform wiring; what this means depends on the implementation, but it's typically used for injecting dependencies, registering listeners or loading assets, automatically. By default, retinazer injects Engine, EntitySystem and Mapper instances, along with any dependencies registered to EngineConfig. Custom WireResolvers can be registered to an EngineConfig.

Usually, it's possible to simply mark a whole class for wiring.
```java
@Wire
public final class WiredSystem extends EntitySystem {
    private Engine engine;
    private ExampleSystem exampleSystem;
    private Mapper<Foo> mFoo;
    // ...
}
```
This will attempt to wire every field, but will not fail if wiring was not performed for a field. Alternatively, individual fields can be annotated with Wire; this will fail if wiring is not performed for the field. Individual fields can be excluded from Wiring using the Ignore annotation.

When some custom wiring is needed, say, registering listeners for kryonet, a custom WireResolver implementation is needed.
```java
public final class ListenerWireResolver implements WireResolver {
    private Connection localConnection;

    public ListenerWireResolver(Connection connection) {
        this.connection = connection;
    }

    @Override
    public boolean wire(Engine engine, Object object, Field field) throws Throwable {
        if (ClassReflection.isAssignableFrom(Listener.class, field.getType()) {
            connection.addListener((Listener) field.get(object));
            return true; // Wiring was performed
        }
        return false; // Wiring was not performed
    }

    @Override
    public boolean unwire(Engine engine, Object object, Field field) throws Throwable {
        if (ClassReflection.isAssignableFrom(Listener.class, field.getType()) {
            connection.removeListener((Listener) field.get(object));
            return true;
        }
        return false;
    }
```

The resolver needs to be registered to an EngineConfig instance. Each resolver will be queried for wiring, and the operation will only be considered performed if one returns true, in which case no remaining resolvers are queried.