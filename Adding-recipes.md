Last time, we added a new item to Minecraft but there was no way for the user to craft it in survival mode. Today, we'll be correcting that by allowing the user to make our 'burning stick' in several ways.

***

To start off, we'll want to plan how the recipes should work. For my item, I want the user to be able to either smelt a blaze rod or craft it using a stick and blaze powder. I planned the recipe using [minecraftrecipedesigner.com](http://www.minecraftrecipedesigner.com):

![](http://minecraftrecipedesigner.com/creations/184774.png)

Once you have a plan, you can start to code it. I'll start off with the smelting recipe as it's the easiest.
``` javascript
// the item is the item that is smelted, the itemstack is the result and the number is the amount of XP gained
// if you want to create multiple items, do 'new ItemStack(burningStickItem, 2)' - where 2 is the item count
CraftRegistry.registerSmeltingRecipe(Items.get("blaze_rod"), new ItemStack(burningStickItem), 10);
```

That's the first recipe done; just the shaped recipe remains. To add this recipe, we'll have to first make a `CraftingRecipe` object.
``` javascript
// the first argument is an array of three strings - each string representing a row of the crafting table
// the first string is the top array
// the second argument is an object specifying the item represented by each letter (space represents a blank slot)
var burningStickRecipe = new CraftingRecipe(["   ", " P ", "S  "], {
    "P" : Items.get("blaze_powder"),
    "S" : Items.get("stick")
});
```
We can then add this to the crafting registry.
``` javascript
// the itemstack is the result of the recipe
CraftRegistry.registerRecipe(new ItemStack(burningStickItem), burningStickRecipe);
```

There's one last thing to note; you can have shapeless recipes: recipes where the ingredients can go anywhere in the crafting table. They're created like this:
``` javascript
// shapeless recipes take an array of the ingredients
var burningStickShapelessRecipe = new CraftingRecipe([Items.get("blaze_powder"), Items.get("stick")]);

// you use 'registerShapelessRecipe' to register shapeless recipes, not 'registerRecipe'
CraftRegistry.registerShapelessRecipe(burningStickShapelessRecipe);
```

You now know how to add crafting recipes to Minecraft. This alone can be used to make mods but we'll also be going through how to add custom blocks next time.