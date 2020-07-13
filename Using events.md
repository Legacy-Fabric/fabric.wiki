Events allow you to run code when a certain action is performed. Legacy Fabric api provides some commonly used events to save modders from the trouble of creating another mixin.

## How to use events in your mod
### Step 1 - Choosing the appropriate initializer
Most events run on both sides, but some only run on the client and one only runs on the server. It is crucial to note that events should be registered in the appropriate initializer, otherwise you may have issues with running the mod on a server or client. Most events should be registered in your `ModInitializer` implementation. Client side events should be registered in your `ClientModInitializer` implementation. Dedicated Server events should be registered in your `DedicatedServerModInitializer` implementation.

### Step 2 - Registering the event
Registering an event should be done in the following way:-
```java
public class Init implements ModInitializer{
  @Override
  public void initialize(){
    [...]
    RegistryItemAddedCallback.EVENT.register((identifier, item) -> {
      // Code here runs when the event is invoked
      System.out.println("Invoked!");
    });
  }
}
```
This particular event runs every time a modded item is registered.  
All events follow the same syntax, but some may have a different number of parameters in the lambda expression.

## List of all available events
**Lifecycle events**
|             Name             |                        Description                       |  Side  |
|:----------------------------:|:--------------------------------------------------------:|:------:|
| ClientTickCallback           | Runs every tick on the client                            | Client |
| ClientStopCallback           | Runs when the client stops                               | Client |
| ClientStartCallback          | Runs a while after the client starts                     | Client |
| GameOptionsSavedCallback     | Runs every time the game options are saved to the file   | Client |
| ItemTooltipCallback          | Runs every time a tooltip is built                       | Client |
| LanServerPublishedCallback   | Runs every time an integrated server is opened to Lan    | Client |
| OutOfMemoryCallback          | Runs when the client catches an OutOfMemoryError         | Client |
| ServerTickCallback           | Runs every tick on the server                            | Both   |
| ServerStopCallback           | Runs a while before the server stops                     | Both   |
| ServerStartCallback          | Runs a while after the server starts                     | Both   |
| PlayerDisconnectCallback     | Runs when a player disconnects from the server           | Both   |
| PlayerConnectCallback        | Runs when a player connects to the server                | Both   |
| DedicatedServerSetupCallback | Runs shortly after the server initializes all properties | Server |
| ChunksSavedCallback          | Runs when a world's chunks are saved                     | Both   |
| EntityHurtCallback           | Runs when an entity is hurt                              | Both   |
| EntityKilledCallback         | Runs when an entity is killed                            | Both   |
| LightningStruckCallback      | Runs when lightning strikes in the world                 | Both   |
| ServerPlayerTickCallback     | Runs every tick on a ServerPlayerEntity                  | Both   |
| WorldTickCallback            | Runs every tick on a World                               | Both   |



**Interaction events**
|              Name             |                      Description                     |  Side  |
|:-----------------------------:|:----------------------------------------------------:|:------:|
| ClientPickBlockApplyCallback  | Runs before a block is picked                        | Client |
| ClientPickBlockCallback       | Runs when a container is picked. This is deprecated. | Client |
| ClientPickBlockGatherCallback | Runs after a block is picked                         | Client |
| AttackBlockCallback           | Runs when a block is attacked by a player            | Both   |
| AttackEntityCallback          | Runs when an entity is attacked by a player          | Both   |
| UseBlockCallback              | Runs when a block is used by a player                | Both   |
| UseEntityCallback             | Runs when an entity is used by a player              | Both   |



**Registry events**
|            Name            |                       Description                      | Side |
|:--------------------------:|:------------------------------------------------------:|:----:|
| RegistryBlockAddedCallback | Runs when a block is registered by the fabric registry | Both |
| RegistryItemAddedCallback  | Runs when an item is registered by the fabric registry | Both |



**Networking events**
|          Name         |                   Description                   | Side |
|:---------------------:|:-----------------------------------------------:|:----:|
| C2SPacketTypeCallback | Runs when a custom packet is sent by the client | Both |
| S2CPacketTypeCallback | Runs when a custom packet is sent by the server | Both |



**Other events**
|               Name              |                Description               | Module      | Side |
|:-------------------------------:|:----------------------------------------:|-------------|:----:|
| FabricCommandRegisteredCallback | Runs when a custom command is registered | Commands v0 | Both |
