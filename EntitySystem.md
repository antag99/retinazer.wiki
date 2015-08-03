Systems are used to implement the logic of a game. Retinazer provides some built-in system implementations; see for example [[EntityProcessorSystem]].

A system implementation must extend the EntitySystem class. Events are used for communication between different systems and the engine. An example system could be one that prints some text every frame.

```java
public final class HelloSystem extends EntitySystem {
    @EventHandler
    private void update(UpdateEvent event) {
        System.out.println("Hello, world!");
    }
}
```

Some built-in events are dispatched by the Engine.

| Event            | Description                                |
|------------------|--------------------------------------------|
| InitializeEvent  | Dispatched when the engine is initialized. |
| DestroyEvent     | Dispatched when the engine is reset.       |
| UpdateEvent      | Dispatched when the engine is updated.     |

Systems can hook into these events using the `EventHandler` annotation.
