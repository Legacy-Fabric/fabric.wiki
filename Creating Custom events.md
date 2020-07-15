Fabric API provides a system that allows mods to react to events that occur in the game. Events are hooks that satisfy common use cases and/or provide enhanced compatibility and performance between mods that hook into the same areas of the code. The use of events often substitutes the use of mixins. Fabric API provides events for important areas in the Minecraft codebase that multiple modders may be interested in hooking into. Some areas do not have hooks, so you can opt to use a mixin, or create your own event.

### Creating a callback interface
The callback interface describes what must be implemented by event listeners that will listen to your event. The callback interface also describes how the event will be called from our mixin. It is conventional to place an Event object as a field in the callback interface, which will identify our actual event.

You'll need to create an interface that has an Event instance and method for response implementation. A basic setup for a sheep spawned callback is:
```java
public interface SheepSpawnedCallback {

    Event<SheepSpawnedCallback> EVENT = EventFactory.createArrayBacked(SheepSpawnedCallback.class,
        (listeners) -> (sheep, world) -> {
            for (SheepShearCallback callback : listeners) {
                callback.spawned(sheep, world);
            }
    });

    void spawned(SheepEntity sheep, World world);
}
```

### Triggering the event
We now have the basic event skeleton, but we need to trigger it. Because we want to have the event called when a player attempts to shear a sheep, we call the event invoker in the SheepEntity constructor.

```java
@Mixin(SheepEntity.class)
public class SheepShearMixin {

    @Inject(at = @At("RETURN"), method = "<init>", cancellable = true)
    private void spawned(World world, CallbackInfo info) {
        SheepSpawnedCallback.EVENT.invoker().spawned((SheepEntity) (Object) this, world);
    }
}
```

You can then use the usual way of registering events to test it.
