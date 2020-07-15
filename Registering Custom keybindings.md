Minecraft handles user input from peripherals such as the keyboard & mouse using key-binds. When you press W your character moves forward, and when you press E your inventory opens. Every keybinding can also be configured with the settings menu, so you can make your player move with arrow keys instead of WASD if you so desire.

### Creating the keybind
Declare one of these in your Client mod initializer:
```java
public static final KeyBinding MY_KEYBINDING = new KeyBinding("key.translation.key", Keyboard.KEY_GRAVE, "key.categories.movement");
```
Keyboard.KEY_GRAVE can be replaced with whatever key you want the binding to default to. The category is related to how the keybinding is grouped in the settings page.

### Registering the keyBinding
To register your keybinding, register using the **KeyBindingHelper, in the client mod initializer**:
```java
KeyBindingHelper.registerKeyBinding(MyMod.MY_KEYBINDING);
```

### Responding to the keybind
Unfortunately, there's no clear-cut way to respond to a keybinding. Most would agree the best way is to hook into the client tick event:
```java
ClientTickCallback.EVENT.register(client -> {
    while (keyBinding.wasPressed()) {
       System.out.println("pressed!");
    }
});
```
Keep note that this is entirely client-side. To have the server respond to a keybind, you'll need to send a [custom packet](Networking with Custom packets) and have the server handle it separately.
