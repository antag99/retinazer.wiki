## Configurating an Engine instance
Retinazer does not permit adding/removing new systems, component types, event types or dependencies once the engine is created. `EngineConfig` is used for specifying those properties before instantiating an engine. Note that all `EngineConfig` instances are immutable; a new copy of the configuration is returned each time a modification is made. Therefore, the preferred way of using it is through a fluent interface.

Example configuration:
```java
Engine engine = EngineConfig.create()
        .withSystem(new MovementSystem())
        .withComponentType(PositionComponent.class)
        .withComponentType(VelocityComponent.class)
        .withEventType(MovementEvent.class)
        .finish();
```

If you are too lazy to add everything manually, you can use a library like [reflections](https://github.com/ronmamo/reflections) to find classes:
```java
Reflections reflections = ...;
EngineConfig config = EngineConfig.create();
for (Class<? extends EntitySystem> systemType : reflections.getSubTypesOf(EntitySystem.class)) {
    config = config.withSystem(systemType.newInstance()); // and handle the exceptions :(
}
for (Class<? extends Component> componentType : reflections.getSubTypesOf(Component.class)) {
    config = config.withComponentType(componentType);
}
for (Class<? extends Event> eventType : reflections.getSubTypesOf(Event.class)) {
    config = config.withEventType(eventType);
}
```
In a real-world application, it's probably a good idea to also require an annotation to be present on registered types, as otherwise unintended classes (such as those internal to retinazer) may be registered.

#### Retrieving configuration
The registered component types can be obtained using `getComponentTypes()`, and registered event types can be obtained using `getEventTypes()`. Entity systems can be obtained using `getSystems()` and `getSystem(Class<? extends EntitySystem>)`.

## Implementing an entity system
Entity systems handle the actual logic of the game world. Usually, they are used to process entities. The `update()` method of an entity system is called every time `Engine.update()` is called. `beforeUpdate()` is called first of all for every system, and `afterUpdate()` is called after `update()` has been called for every system. An entity system may specify it's priority using `getPriority()` - lower value means it will be executed first.

Example system:
```java
public final class ExampleSystem extends EntitySystem {
    @Override
    public void initialize() {
    }

    @Override
    public void destroy() {
    }

    @Override
    public void beforeUpdate() {
    }

    @Override
    public void update() {
    }

    @Override
    public void afterUpdate() {
    }

    @Override
    public int getPriority() {
        return -5;
    }
}
```

#### EntitySet and EntityProcessor
An EntitySet provides access to entities with a specific set of components; see the Family class. EntityProcessor is an interface that offers a single method called `process(Entity)`. To process all entities in a set, the method `process(EntityProcessor)` of EntitySet can be used.

Engine offers two methods for retrieving an EntitySet; `getEntities()`, which returns all currently active entities, and `getEntitiesFor(FamilyConfig)`, which returns all entities that match a specific family.

#### EntityProcessorSystem
EntityProcessorSystem can be used for processing entities of a specific Family without boilerplate.

Example entity processor system:
```java
public final class MovementSystem extends EntityProcessorSystem {
    private @Inject ComponentMapper<PositionComponent> positionMapper;
    private @Inject ComponentMapper<VelocityComponent> velocityMapper;

    public MovementSystem() {
        super(Family.with(PositionComponent.class, VelocityComponent.class));
    }

    @Override
    public void process(Entity entity) {
        PositionComponent position = positionMapper.get(entity);
        VelocityComponent velocity = velocityMapper.get(entity);

        float deltaTime = entity.getEngine().getDeltaTime();
        position.x += velocity.x * deltaTime;
        position.y += velocity.y * deltaTime;
    }
}
```

#### Dependency injection
Dependency injection is used to provide dependencies to entity systems. Some built-in types are provided:
Engine instances, ComponentMapper instances and EntitySystem instances. Other types can be registered using the `withDependency` method of EngineConfig. Dependency injection is performed automatically for entity systems; the `injectDependencies` and `uninjectDependencies` methods of Engine can be used with other objects. The `@Inject` annotation is used for marking fields for dependency injection. If a dependency is not found, an `IllegalArgumentException` is thrown.

#### Events
Events are used for communicating between systems when something happens. Retinazer provides built-in event management tailored for filtering events based on entities and their components. The EventListener interface needs to be implemented by event listeners. All systems implement EventListener, and are automatically registered as listeners during initialization. Then the `@EventHandler` annotation can be used for registering methods as listeners. Methods handling event must take the event they are handling as the only argument.
```java
@EventHandler
private void handleCollisionEvent(CollisionEvent event) {
    // ...
}
```

Engine provides three methods for dealing with events:
- `dispatchEvent(Event)`, for dispatching an event
- `addEventListener(EventListener)`, for adding an event listener
- `removeEventListener(EventListener)`, for removing an event listener

To dispatch an event to all registered listeners, use the `dispatchEvent(Event)` method of Engine.
```java
Entity a = ...;
Entity b = ...;
dispatchEvent(new CollisionEvent(a, b));
```

The most powerful feature of events is filtering them based on entities. The `@WithEntity` annotation can be used for this. It takes the name of the property holding the entity and the with/exclude filters of families.
```java
public final class DamageEvent implements Event {
    private Entity entity;
    private int damage;

    public DamageEvent(Entity entity, int damage) {
        this.entity = entity;
        this.damage = damage;
    }

    public Entity getEntity() {
        return entity;
    }

    public int getDamage() {
        return damage;
    }
}
```
```java
public final class PlayerSystem extends EntitySystem {
    // ...

    @EventHandler({
        @WithEntity(name = "entity", with = {
            PlayerComponent.class
        }, exclude = DeadComponent.class /* exclude dead players :P */)
    })
    private void handlePlayerDamage(DamageEvent event) {
        // The event will only be received if the associated entity
        // has a PlayerComponent and not a DeadComponent.
        // ...
    }
}
```


#### Families
Families are used for grouping entities based on their components. Some systems only care about the entities that have a position and image, others want entities that have a position but not a thruster. A family is created in a manner similar to the creation of an engine.

Examples:
```
Family.with(ComponentA.class).exclude(ComponentB.class);
Family.exclude(ComponentB.class).with(ComponentA.class).with(ComponentC.class);
Family.EMPTY.with(ComponentA.class); // equivalent to Family.with(ComponentA.class);
```

#### Entity listeners
Entity listeners are used for being notified when the family membership of an entity is changed; this happens both when the entity is added/removed and when any of it's components are added/removed.

Example:
```java
final class FooListener implements EntityListener {
    @Override
    public void entityAdded(Entity entity) {
    }

    @Override
    public void entityRemoved(Entity entity) {
    }
}

engine.addEntityListener(Family.with(FooComponent.class), new FooListener());
```

There is no notion of priority for entity listeners.

## Entities
Entities can be created using the `createEntity()` method of `Engine`. Note that changes done to entities will not be visible until *after* all systems have been updated.

#### Adding components
To add a component to an entity, use the `add(Component)` method.

#### Removing components
To remove a component from an entity, use the `remove(Class<? extends Component` method.

#### Retrieving components
An easy way of getting a component from an entity is using `get(Class<? extends Component)`. The preferred way of doing this is, however, via a ComponentMapper. To get an Iterable over all the components of an entity, use the `getComponents()` method.

#### ComponentMapper
ComponentMapper provides the fastest access to components, and also supports adding/removing components. They can be retrieved either via dependency injection or by using the `getMapper(Class<? extends Component>)` method of Engine.

## Lifecycle

##### Initialization
- `injectDependencies(Object)` is called with each system
- `initialize()` is called on each system

##### When `update()` is called
- `beforeUpdate()` is called on each system
- `update()` is called on each system
- `afterUpdate()` is called on each system
- Created entities are added (add notifications are carried out)
- Components are added/removed (notifications are carried out)
- Destroyed entities are removed (remove notifications are carried out)

##### When `reset()` is called
- All entities are destroyed (remove notifications are carried out)
- `destroy()` is called on each system
- All entities are removed (no notifications here; don't add new entities)
- All event handlers are removed
- `uninjectDependencies(Object)` is called with each system
- `injectDependencies(Object)` is called with each system
- `initialize()` is called on each system
- The engine is now in it's initial state