### Creating Blocks
Creating a block is as simple as extending the `Block` class
```java
public class MyBlock extends Block {
   public MyBlock(Material material) {
       super(material);
   }
}
```

Unlike modern versions, 1.8.9 has a `register` method in the `Block` and `Item` class. All blocks and items would be registered in their respective classes. Utility classes like `Blocks` and `Items` fetch the items from their hardcoded numeric ids. Unfortunately, the `register` methods are private. There's a simple workaround to this: using an invoker mixin.

The problem arises when two mods register a certain block or item having the same id. An exception is thrown. To prevent it from happening, fabric api completely abstracts numeric ids in the Content Registries module. It also makes registering blocks and items easier. Each method requires two parameters: an Identifier and the item instance. A numeric id will automatically be assigned. Adding and removing mods is also supported without having to worry about world corruption.  
**We strongly discourage using the vanilla way of registering blocks and items.**

### Registering Blocks
```java
public class MyMod implements ModInitializer {
  [...]

  @Override
  public void initialize(){
    [...]
    BlockRegistry.register(new Identifier("mymod", "my_block"), MyMod.MY_BLOCK);
  }
}
```

### Registering Items
```java
public class MyMod implements ModInitializer {
  [...]

  @Override
  public void initialize(){
    [...]
    ItemRegistry.register(new Identifier("mymod", "my_item"), MyMod.MY_ITEM);
    ItemRegistry.register(new Identifier("mymod", "my_block"), new BlockItem(MyMod.MY_BLOCK));
  }
}
```



These utility methods can also be used in an assignment by passing an instance of the item class as a parameter. For example:-
```java
public static final Item MY_ITEM = ItemRegistry.register(new Identifier("mymod", "my_item"), new MyItem());
```
