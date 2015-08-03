Usually, an entity system needs to process entities with a specific component composition. This can be achieved by using EntityProcessorSystem. An example could be a MovementSystem, which processes entities with a PositionComponent and VelocityComponent.

```java
public final class MovementSystem extends EntityProcessorSystem {
    public MovementSystem() {
        super(Family.with(PositionComponent.class, VelocityComponent.class);
    }

    @Override
    public void process(Entity entity) {
        PositionComponent position = entity.get(PositionComponent.class);
        VelocityComponent velocity = entity.get(VelocityComponent.class);

        // Typically, the velocity is mutliplied by a "delta time"; the time in seconds between
        // each call to update(). This is, for simplicity, omitted from this example.
        position.setX(position.getX() + velocity.getVelocityX());
        position.setY(position.getY() + velocity.getVelocityY());
    }
}
```
