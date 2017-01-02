Today, we'll be looking at how to create your own custom blocks and give them some functionality.

***

Like with items, you need to start off by creating a texture folder for the block textures. This folder should be located at `yourMod\textures\block`.

Once you've done that, it's a good idea to plan what you're going to add and create a texture for it. I've decided to make a burning block:
![](http://i.imgur.com/Hu7CH2h.png)

We can now actually write the code for this new block, doing this by instantiating a `Block` object. Like `Item`, it takes a JavaScript object that contains the main properties of the block. These can all be found in the documentation but for today, I'll just be using the `material` property (affects the block sounds and strength) and the `onCollide` function (called when an entity collides with it):
```javascript
// instantiate the block object
var burningBlock = new Block({
    // set the material to rock - this can be several different material types (take a look at the Material docs)
    material : Material.ROCK
    
    // called whenever an entity collides with the block (walks on it, etc)
    onCollide : function(world, pos, entity) {
        // check that we are running on the server side
        if(!world.isRemote()) {
            // set the entity on fire for 5 seconds :)
            entity.setFire(5);
        }
    }
}).setCreativeTab(CreativeTabs.BLOCK);
```

This creates the block object (and daisy-chains the setting of the creative tab) but does not actually add the block into the game. To do this, you need to register the block under the same name as it's texture in a similar manner to how items are registered.
```javascript
// make sure that the name you use to register the block is the same as the one that you use for the texture
BlockRegistry.registerBlock(burningBlock, "burningBlock");

// setting the name of the block using the ID specified when registering
LanguageRegistry.addBlockEntry("en_US", "burningBlock", "Burning Block");
```

That's all you need! If you followed all of the steps correctly then you should find your block in the game as mine is below:
![](http://i.imgur.com/grrLNha.png)
Next time, we'll be looking at how to enhance your blocks by giving them custom models.