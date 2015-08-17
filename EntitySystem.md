Systems are used to implement the logic of a game. There are in general two kinds of systems; end-user systems, that implement game logic, and specialized systems, that provide base functionality for use by other systems. An example specialized system is [[EntityProcessorSystem]].

All systems need to be a direct or indirect subclass of `EntitySystem`. An example system implementation that screams "Hello, world!" every frame:

```java
public final class HelloSystem extends EntitySystem {
    @Override
    public void update() {
        System.out.println("Hello, world!");
    }
}
```

End-user systems should be `final`. Specialized systems should be `abstract`. End-user systems use `initialize()` for initialization, whereas specialized systems use `setEngine(Engine)`. If a specialized system overrides `update()`, it should declared it `final`, to avoid the ambiguity of whether it's necessary to call `super.update()`. Optionally, specialized systems may provide a `protected` method delegated from `update()`, such as the `processEntities()` method of`EntityProcessorSystem`.

System constructors should not be used for initialization, as no context is available when the system is instantiated; they are however very useful for passing system settings, such as the group of entities to process.