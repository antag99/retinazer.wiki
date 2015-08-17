Usually, an entity system needs to process entities with a specific component composition. This can be achieved by using EntityProcessorSystem. An example could be a MovementSystem, which processes entities with a Position and Velocity.

Configuration for determining what entities that need to be processed are passed to the constructor of `EntityProcessorSystem`. This is specified by a FamilyConfig instance, which can be created by using `Family.all(...)` and `Family.exclude(...)`. See [[Family]] for details.

Mappers are used for getting components from an entity. Entities are nothing but integers; see [[Entity]] for details. Mappers can be auto-injected by placing the Wire annotation on either the whole class or the individual fields, see [[Wire]] for details. See [[Mapper]] for further usage instructions.

```java
@Wire
public final class MovementSystem extends EntityProcessorSystem {
    private Mapper<Position> mPosition;
    private Mapper<Velocity> mVelocity;

    public MovementSystem() {
        super(Family.with(Position.class, Velocity.class);
    }

    @Override
    public void process(int entity) {
        Position position = mPosition.get(entity);
        Velocity velocity = mVelocity.get(entity);

        // Typically, the velocity is multiplied by a "delta time"; the time in seconds between
        // each call to update(). This is, for simplicity, omitted from this example.
        position.setX(position.getX() + velocity.getVelocityX());
        position.setY(position.getY() + velocity.getVelocityY());
    }
}
```
