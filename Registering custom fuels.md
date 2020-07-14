Registering a fuel is simple. Add the following code to your `ModInitializer` class to make your item behave like fuel.
```java
[...]
FuelRegistry.INSTANCE.register(MyMod.MY_ITEM, 200);
```
The method requires two parameters, the first one being the item. The second one specifies how long the item can burn. Most vanilla items use 200.
