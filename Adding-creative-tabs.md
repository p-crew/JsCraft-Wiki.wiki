Today, we'll be learning how to add custom creative tabs to Minecraft where you can later add your own blocks and items.

***

To start off with, you'll need to just have a basic mod template, like the one [here](https://github.com/pcr3w/JsCraft-Wiki/wiki/Mod-Template). Once you have that, all of the code we write can go straight into the `init` function of the mod - it needs to run before Minecraft is fully loaded.

Creative tabs are very simple to make, you simply need to have a name (used internally, we'll be learning how to give them a proper name later on) and an item to be the icon. For mine, I'll use a dirt block.
``` javascript
var customCreativeTab = new CreativeTabs("customCreativeTab", Blocks.get("dirt").getItem());
```
That's it! When you open up Minecraft, nothing will actually happen because we haven't added any items or blocks to it yet. We'll be learning how to create custom items next time, so you can use your custom creative tab to store it.