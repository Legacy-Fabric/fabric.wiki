Registering a fuel is very simple. To make your item or block act as a fuel, add the following code to your `ModInitializer` class.
```java
[...]
FuelRegistry.INSTANCE.register(MyMod.MY_ITEM, 200);
```
The method requires two parameters, the first one being the item. The second one specifies how long the item can burn. Most vanilla items use 200.
