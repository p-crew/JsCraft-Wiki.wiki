Today, we'll be adding custom items to Minecraft. This is fairly simple to do but can lead to confusing errors if you don't do it correctly - if you follow this tutorial correctly then nothing should go wrong.

***

To start off with, you may want to plan what your item should be. I'll be adding a stick that sets entities on fire when you hit them.

Once you know what you want to do, it's a good idea to create the texture for the item. This texture will need to go in a folder located here: `yourModName\textures\item`. For example:
![](http://i.imgur.com/Pt78GVz.png)
For my item, I used the following texture.

![](http://i.imgur.com/And0C22.png)

Once the texture is sorted, you need to actually add the item to Minecraft. You start by creating a new Item to represent your item.
``` javascript
var burningStickItem = new Item({});
```
The item takes a JavaScript object containing some of the functions the item can do. All of the arguments are optional, but as my item needs to burn hit entities, I'll add the `onLeftClickEntity` function:
``` javascript
var burningStickItem = new Item({
    onLeftClickEntity : function(itemstack, player, entity) {
        // handling code here
    }
});
```
In the `onLeftClickEntity` function, I need to set the entity on fire. This can only be done on the server side so I need to check before I do it.
``` javascript
if(World.isServer()) {
    // set the entity on fire for 2 seconds
    entity.setFire(2);
}
```
Finally, I need to set the creative tab of my item so that it shows up in the creative inventory. I'll be using the creative tab we made last time.
``` javascript
burningStickItem.setCreativeTab(customCreativeTab);
```
The only thing left to do now is registering the item. This is done very simply with the following code.
``` javascript
ItemRegistry.registerItem(burningStickItem, "burningStickItem");
```
And there we go! Our custom item has been added to Minecraft.
![](http://i.imgur.com/lZDBYmk.png)

Next time, we'll be learning how to add custom crafting recipes so that your items can be created by those playing in survival mode.