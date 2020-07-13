Events allow you to run code when a certain action is performed. Legacy Fabric api provides some commonly used events to save modders from the trouble of creating another mixin.

### How to use events in your mod
TODO

### Currently provided events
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

**Inter
