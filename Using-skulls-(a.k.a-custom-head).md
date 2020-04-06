# Before you begin
This page will describe how to use custom skull texture in your addon. We'll use CSCore-Lib2, which is shaded inside Slimefun.

# Creating a skull texture
> If you have a skull texture (either a textures.minecraft.net URL or a Base64 texture) then you might want to skip this part

For the texture, I'll use [paint.net](https://getpaint.net). It's a software that allow me to edit image file with transparent pixels. Of course you can use other software like Adobe Photoshop or Microsoft Paint, or even use the 3D skin editor if you want to.

For the texture URL part, I'll use [mineskin.org](https://mineskin.org/). It's a website that allow you to create a skull texture without uploading directly to your Minecraft account.

Once you've uploaded your texture, you'll get texture data, texture signature, etc... but we only need the hash of the texture, which is the part after ``textures.minecraft.net/texture/`` in the Texture URL field. For example, I'll use [Resonant Ender Liquid](https://mineskin.org/537533929) texture, so the hash of it is ``92db9e7ebb60b27e9c016fbc13a7d4e76a4ec7b4b3af5cb7976952090ad4cbbd``

> You can also use Base64 (a.k.a texture data) as well, but it takes a bit more storage space, which is not good in my opinion.

# Into the ``SkullItem``!
``SkullItem`` is a part of CSCore-Lib2. It allow you to create a item with custom skull texture.

Right now, ``SkullItem`` has 8 static methods. We'll use ``SkullItem.fromHash(String)`` to create a item. For example, the Resonant Ender Liquid item can be created by using the following code:
```java
ItemStack resonantEnderLiquid = SkullItem.fromHash("92db9e7ebb60b27e9c016fbc13a7d4e76a4ec7b4b3af5cb7976952090ad4cbbd");
```

**Pro-tip**: You can change the name and lore of it by using ``new CustomItem(ItemStack, String, String)``!
```java
ItemStack resonantEnderLiquid = new CustomItem(
    SkullItem.fromHash("92db9e7ebb60b27e9c016fbc13a7d4e76a4ec7b4b3af5cb7976952090ad4cbbd"),
    "&bResonant Ender",
    "",
    "&cHOW THE HELL DID YOU GOT",
    "&CTHIS BLOCK???"
);
```

# Change the skull block texture with ``SkullBlock``
Unfortunately, there's no ``SkullBlock.setFromHash``, which is sucks, right? Don't worry, I've wrote a method for you:
```java
public static void setSkullFromHash(Block b, String hash) {
    final String url = "{\"textures\":{\"SKIN\":{\"url\":\"http://textures.minecraft.net/texture/" + hash + "\"}}}";
    final String base64 = Base64.getEncoder().encodeToString(url.getBytes());
    SkullBlock.setFromBase64(b, base64);
}
```

To set the skull block texture, simply call ``SomewhereInYourUtilityClass.setSkullFromHash(block, "<hash>")``.

**Note**: If you're setting the block texture from ``BlockTicker#tick`` and it's asynchronized, then you must use ``Bukkit.getScheduler().runTask`` to successfully change the texture:
```java
Bukkit.getScheduler().runTask(pluginInstance, () -> {
    SomewhereInYourUtilityClass.setSkullFromHash(block, "<hash>");
});
```