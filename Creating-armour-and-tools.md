This time, we'll be going over how to make your own custom armour and tools for your mod.

***

You'll first need to create a new folder in your `textures` folder called `armour` where you can store the armour textures. The `textures` folder should look something like this:
![](http://i.imgur.com/6NeqpwF.png)

You then need to find some textures for your armour and tools; I've used some ones from an old mod I worked on but using recoloured iron or diamond textures may be a good idea. The armour layer textures need to go in the `armour` folder and the tool and armour icons need to go in the standard `items` folder. Be careful when naming the textures - the items must be the same name as the ID they're going to have and the armour must follow this convention: `<itemID>_layer_<layer>`, where `itemID` is the ID of the armour and `layer` is either 1 or 2.
![](http://i.imgur.com/3coS18r.png)
![](http://i.imgur.com/AhIbXxQ.png)

Now all of the textures are sorted, we can start adding them in code. I'm starting off using the base template found [here](https://github.com/pcr3w/JsCraft-Wiki/wiki/Mod-Template) but this can be added to any mod you want.

All armour needs an `ArmourMaterial` that it uses for the base stats. I've commented what all of the numbers are so feel free to change any of them for your armour.
```javascript
// the arguments are: (name, durability, damage reduction, enchantability)
// the armour reduction reduces damage per piece of armour - helmet, chestplate, leggings, boots
// make sure that the name you use is the same used for the armour layer textures
var customArmourMaterial = new ArmourMaterial("customArmour", 16, [3, 8, 6, 3], 30);
```

Once we have an `ArmourMaterial`, we can start making the armour. All armour items are created in much the same way, so I'll just show you how to do it for a chestplate.
```javascript
// armour items are created in exactly the same way as a normal item and share all of the properties of a normal item
// the available armour items are: HelmetItem, ChestplateItem, LeggingsItem and BootsItem
var customChestplate = new ChestplateItem({
    // the armour material is required as it is used to determine the properties of the armour
    material : customArmourMaterial,

    // this is unique to armour and is called when the player is wearing the piece of armour
    // use it to give special effects to armour when worn
    onArmourTick : function(world, player, itemstack) {
        // do an action here
    }
});

// register the armour in the same way as an item
ItemRegistry.registerItem(customChestplate, "customChestplate");
// add a translation for the armour in the same way as an item
LanguageRegistry.addItemEntry("en_US", "customChestplate", "Custom Chestplate");

```

That's armour done, now for tools. Tools are made in a similar way to armour - they require a `ToolMaterial` and all have the same properties.
```javascript
// the tool material determines the specs of the tools
// the arguments are: (name, harvest level, durability, efficiency, damage, enchantability)
// the harvest level determines how hard of a block the tools can harvest - 3 is diamond and 0 is wood
var customToolMaterial = new ToolMaterial("customToolMaterial", 3, 5000, 25, 45, 30);
```

For more details on tool materials, take a look at [this](http://bedrockminer.jimdo.com/modding-tutorials/basic-modding-1-7/custom-tools-swords/). We can now make our new tools. As they're all made in the same way, I'll just show you how to make a sword.
```javascript
// all tools are made in the same way
// the available tools are: SwordItem, HoeItem, PickaxeItem, AxeItem and SpadeItem
var customSword = new SwordItem({
    // the material is required as it determines the properties of the tool
    material : customToolMaterial

// note the setRenderType here, sword uses ItemRegistry.SWORD and the other tools use ItemRegistry.TOOL
}).setRenderType(ItemRegistry.SWORD);

// register the tool in the same way as an item
ItemRegistry.registerItem(customSword, "customSword");
// add a translation for the tool in the same way as an item
LanguageRegistry.addItemEntry("en_US", "customSword", "Custom Sword");
```

You should now know how to make your own tools and armour. Seeing as I only showed you a chestplate and sword, try to make the rest on your own. Next time, we'll be looking at the plugin system.

![](http://i.imgur.com/wqcP3ra.png)