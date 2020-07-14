Fabric api provides a way of having more than 10 itemgroups. It does this by creating pages. Each page can have 9 itemgroups.
![itemgroups](https://cdn.discordapp.com/attachments/679805507346759687/731729041198940261/unknown.png)

### Creating a custom ItemGroup
The `FabricItemGroupBuilder` class provides useful methods for the creation of itemgroups. Each itemgroup requires two variables: the itemgroup's identifier and a supplier that returns a itemstack which is used as the itemgroup's logo.
```java
public static final ItemGroup MY_ITEMGROUP = FabricItemGroupBuilder.create(new Identifier("mymod", "my_itemgroup"))
                              .icon(() -> new ItemStack(MyMod.MY_ITEM))
                              .build();
```
or
```java
public static final ItemGroup MY_ITEMGROUP = FabricItemGroupBuilder.build(new Identifier("mymod", "my_itemgroup"), () -> new ItemStack(MyMod.MY_ITEM));
```

You can then override methods in your item class to insert items into your itemgroup.


### Directly adding items to an ItemGroup
`FabricItemGroupBuilder` also provides the `appendItems` method to directly insert items into the itemgroup. Note that this will prevent the items from appearing in search results. It requires a `Consumer` and returns an instance of the itemgroup builder.
```java
public static final ItemGroup MY_ITEMGROUP = FabricItemGroupBuilder.create(new Identifier("mymod", "my_itemgroup"))
                              .icon(() -> MyMod.MY_ITEM)
                              .appendItems((list) -> {
                                list.add(new ItemStack(Blocks.DIRT));
                              })
                              .build();
```
