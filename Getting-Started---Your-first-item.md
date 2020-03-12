In the offical wiki, TheBusyBiscuit told us to use ``SlimefunItem`` constructor. But no, I won't listen to him, imma go extend that class instead.

# Category
To categorize your items, you must either create a new category or use existing categories. No you can't put the ``category`` field as ``null``, as it would throw ``NullPointerException``

To create a category is easy, all you need to do is to use ``Category`` constructor:
```java
new Category(new NamespacedKey(pluginInstance, "categoryName"), displayItem);
```
where ``"categoryName"`` is the "ID" of category, and ``displayItem`` is the ``ItemStack``.

**Pro-tip**: Use ``CustomItem`` from CS-CoreLib to create ``ItemStack`` with custom name and lore faster:
```java
new CustomItem(Material.STONE, "Epic Stone", "lore1", "lore2"/*, lore3... */);
```

You can also use existing categories by using ``Categories.<ID/Name>``, But you know what, I never use them, except for easter egg items like ``The F Staff``

# Item
You can either use ``new SlimefunItem`` or extend it. I recommend to use ``new SlimefunItem`` for materials, and ``extends SlimefunItem`` for special weapons/machines. But for this, I'll extends it instead.

Create a new class (for example, ``MyEpicBlock``) extends ``SlimefunItem``. You'll be asked to add a constructor. I mostly uses ``SlimefunItem(Category, SlimefunItemStack, RecipeType, ItemStack[])``, but you can also use other constructor too.

## SlimefunItemStack
### What the hell it this?
It's basically ``ItemStack``, but with ID of the item inside NBT tag. This is important, as if any display thing of the item (like for example, display name or lore), it still be detectable as Slimefun item.

### Does that mean I can use it like normal ItemStack
ofc yes y not tho?

## RecipeType
This is the recipe type for ``ItemStack[]``. For example, if you want it to be only craftable on Enhanced Crafting Table, you must use ``RecipeType.ENHANCED_CRAFTING_TABLE``

## ItemStack[]
This is the recipe that's shown in your Slimefun Guide. It's also be used for checking recipe and other stuffs. For enhanced crafting table, you must have 9 items in that array. For air item, you must use ``null``

Example:
```java
new ItemStack[] {
    null, new ItemStack(Material.STONE), null,
    null, new ItemStack(Material.STONE), null,
    null, new ItemStack(Material.STONE), null}
```
**An0tH3r Pro-tip**: You can use ``SlimefunItems.<ID>`` to get item from Slimefun. For example, ``SlimefunItems.STEEL_INGOT``

# Register item
This is the important part. Without registering the item, you won't be able to find it in Slimefun Guide. To regiser, simply use ``SlimefunItem#register(pluginInstance)``
```java
// Assume that these code are in plugin's onEnable()
MyEpicBlock epicc = new MyEpicBlock();
epicc.register(this);
```