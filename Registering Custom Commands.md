Fabric api provides utilities for registering commands through the Commands module. It also allows easier creation of sided commands. To register a command, add the following code to your mod initializer.
```java
[...]
FabricCommandRegistry.INSTANCE.register(MyMod.MY_COMMAND, CommandSide.COMMON);
```


`CommandSide` is an enum which tells which side(s) the command should be registered. It's values are `COMMON`, `CLIENT` and `SERVER`.
* `COMMON` - Both sides (/give, /setblock)
* `CLIENT` - Only on the client (/publish)
* `SERVER` - Only on a dedicated server (/op, /ban)


You could also use the default `register` method, which sets the side to `CommandSide.COMMON`
```java
[...]
FabricCommandRegistry.INSTANCE.register(MyMod.MY_COMMAND);
```
