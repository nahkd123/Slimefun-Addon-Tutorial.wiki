Handling click events is great, because we can create cool thing (for example, **The F Wand**, right clicking will force everyone to say F).

Now you might think: "It's very easy, just simply register ``Listener`` and then check if that item is the item that we want then cancel event and do stuffs.". Sure you can do that, but you can also add click handler right inside ``SlimefunItem``.

# Create new ``SlimefunItem``
I've told you about this in **Getting Started** section, so if you don't know how to create new item, take a look at it.

Anyways, I'm going to create **The F Wand**. Here is the code for it:
```java
public class TheFWand extends SlimefunItem {
    private static final SlimefunItemStack ITEM = new SlimefunItemStack("THE_F_WAND", Material.STICK, "&eThe F Wand", "", "&fForce everyone to say", "&fF");
    
    public TheFWand(Category category) {
        super(category, ITEM, RecipeType.ENHANCED_CRAFTING_TABLE, new ItemStack[] {
            null                                     , new ItemStack(Material.DIAMOND_BLOCK)    , null,
            new ItemStack(Material.DIAMOND_BLOCK)    , new ItemStack(Material.NETHER_STAR)      , new ItemStack(Material.DIAMOND_BLOCK),
            null                                     , new ItemStack(Material.DIAMOND_BLOCK)    , null
        });
    }
}
```
Note that I've extended the ``SlimefunItem`` class, because it's easier to do like this, rather than using ``new SlimefunItem...``, then apply click handler. If I do so, that would be a huge mess for me.

# Apply click handler
In ``SlimefunItem``, we have ``addItemHandler(ItemHandler...)``. This is the method that we're going to use.

Simply call ``addItemHandler`` with ``ItemUseHandler`` interface and you're done.
```java
// We're still on constructor
addItemHandler(new ItemUseHandler() {
    @Override
    public void onRightClick(PlayerRightClickEvent event) {
        for (Player p : Bukkit.getServer().getOnlinePlayers()) Bukkit.broadcastMessage("<" + p.getName() + "> F");
    }
})
```

**Protip**: ``ItemUseHandler`` interface is the functional interface. Instead of calling the constructor, we can use lambda expression:
```java
addItemHandler((event) -> {
    for (Player p : Bukkit.getServer().getOnlinePlayers()) Bukkit.broadcastMessage("<" + p.getName() + "> F");
});
```