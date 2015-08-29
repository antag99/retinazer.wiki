Next up is constructing the game world. This is done by creating an `EngineConfig` and adding systems to it. Note that `EngineConfig` is also used for other purposes, such as registering `WireResolver` instances.

```java
Engine engine = new Engine(new EngineConfig()
        .addSystem(new MovementSystem()));
```

This creates a new `Engine` with one system, `MovementSystem`. It should be noted that most methods of `EngineConfig` return `this`, to support chaining operations.

But what is `MovementSystem`? In our game it could be a system moving entities with a `Position` and `Velocity`.

```java
@Wire // 1.
public final class MovementSystem extends EntityProcessorSystem {
    // 2.
    private Mapper<Position> mPosition;
    private Mapper<Velocity> mVelocity;

    public MovementSystem() {
        super(Family.with(Position.class, Velocity.class)); // 3.
    }

    @Override
    public final void process(int entity) { // 4.
        // 5.
        Position position = mPosition.get(entity);
        Velocity velocity = mVelocity.get(entity);

        float deltaTime = Gdx.graphics.getDeltaTime();
        position.x += velocity.x * deltaTime;
        position.y += velocity.y * deltaTime;
    }
}
```

1. The `@Wire` annotation tells retinazer to inject `Mapper` instances via `MapperWireResolver`.
2. `Mapper` is used for retrieving components from an entity.
3. Families are used to denote a set of entities **with** some components, and some **excluded** components. This system processes entities with `Position` and `Velocity`.
4. The `process(int)` method is called for every entity that has a `Position` and `Velocity`.
5. Components are retrieved using `Mapper` instances.

Note; Naming `Mapper` instances like `m<Component>` is pretty neat and makes your code more concise. An alternative is to use `<component>Mapper`.

Additional note; system implementations should typically be declared `final`, or `abstract` if they provide some specialized processing logic for subclasses, such as `EntityProcessorSystem`.

Definitions of `Position` and `Velocity` could look like this:

```java
public final class Position implements Component {
    public float x, y;
}

public final class Velocity implements Component {
    public float x, y;
}
```

Note that component implementations should **always** be declared `final`. Also, it's unnecessary to use a naming suffix of `Component` (e.g. `PositionComponent`); this only makes the code more verbose.

To create entities that move, one can do this:
```java
Handle entity = engine.createEntity();
entity.add(new Position());
entity.add(new Velocity());
```

Note that the `Handle` instance is reused, so it will be invalid after the next call to `engine.createEntity()`. If an entity reference needs to be stored, it's possible to call `entity.duplicate()` or to retrieve the index using `entity.getIndex()`.