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

That's the first recipe done, just 