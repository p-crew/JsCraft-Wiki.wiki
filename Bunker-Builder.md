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