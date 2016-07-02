Today, we'll be building a mini bunker by setting blocks in the `World`.

***

To start off, make a blank mod (like the template [here](https://github.com/pcr3w/JsCraft-Wiki/wiki/Mod-Template)). We'll then want to have an event listener so that we can actually build the bunker. I'll be using the `ON_PLAYER_JOIN` event so that I can access the player's position.
To build the bunker, we'll need some functions to set blocks in the world. At the moment, there are 2: `setBlock` and `setBlocks`. `setBlock` sets a single block, taking in a position and a block; `setBlocks` fills between 2 positions with a block that you provide. First, let's get the player's position and world:
``` javascript
EventBus.register(Events.ON_PLAYER_JOIN, function(event) {
    // get the world
    var world = event.getPlayer().getWorld();
    // get the player's position
    var playerPosition = event.getPlayer().getPosition();
});
```
We can now start constructing the bunker, using the player's position as the origin for our block placement. We want the bunker to have 4 walls, with a floor and roof - the roof being made of grass for camouflage:
``` javascript
// create the back wall
world.setBlocks(playerPosition.south(5).east(5), playerPosition.south(5).west(5).up(2), Blocks.get("bedrock"));
			
// create the left wall
world.setBlocks(playerPosition.west(5).south(5), playerPosition.west(5).north(5).up(2), Blocks.get("bedrock"));
			
// create the right wall
world.setBlocks(playerPosition.east(5).south(5), playerPosition.east(5).north(5).up(2), Blocks.get("bedrock"));
			
// create the front wall
world.setBlocks(playerPosition.north(5).east(5), playerPosition.north(5).west(5).up(2), Blocks.get("bedrock"));
			
// create the floor
world.setBlocks(playerPosition.south(5).east(5), playerPosition.north(5).west(5), Blocks.get("bedrock"));
			
// create the ceiling
world.setBlocks(playerPosition.south(5).east(5).up(3), playerPosition.north(5).west(5).up(3), Blocks.get("bedrock"));
			
// and the grass roof
world.setBlocks(playerPosition.south(5).east(5).up(4), playerPosition.north(5).west(5).up(4), Blocks.get("grass"));
			
```
Finally, we want to give the player a way to get out so we'll add a doorway.
``` javascript
world.setBlocks(playerPosition.south(5).up(1), playerPosition.south(5).up(2), Blocks.get("air"));
```

If you have typed everything correctly, then you should be greeted with something like this when you load up a world:
![](http://i.imgur.com/U71WU2e.png)

Congratulations! You now know how to set blocks in Minecraft. With this, you can create all sorts of things: castles, mountains, and much more.
Next time, we will be covering how to spawn entities into your world.