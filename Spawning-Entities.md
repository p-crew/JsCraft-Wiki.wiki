Today, we'll be learning how to spawn entities with JsCraft. It's fairly simple, so this tutorial won't be very long.

***

First of all, you need to have somewhere in your code that has access to a `world` object. I'll be using the `ON_PLAYER_JOIN` event but you could use anything that gives you access to the world.
``` javascript
EventBus.register(Events.ON_PLAYER_JOIN, function(event) {
    var player = event.getPlayer();

    // I can access the world like this
    var world = player.getWorld();
});
```
We now want to create an entity to spawn in the world. This can be done by simply creating a new entity object of the entity type that you want.
``` javascript
// most entities need to be given a world
var creeperEntity = new CreeperEntity(world);
```
If we tried to spawn in this entity then nothing would happen as we haven't yet set it's position.
``` javascript
// set the creeper's position to 2 blocks above the player
creeperEntity.setPosition(player.getPosition().up(2));
```
Now that we have set the creeper's position, we can spawn it into the world. You can only spawn entities on the server side, so you may want to surround everything in an `if` statement to check.
``` javascript
EventBus.register(Events.ON_PLAYER_JOIN, function(event) {
    var player = event.getPlayer();
    var world = player.getWorld();

    // you could also do '!world.isRemote()'
    if(world.isServer()) {
        var creeperEntity = new CreeperEntity(world);
        creeperEntity.setPosition(player.getPosition().up(2));

        world.spawnEntity(creeperEntity);
    }
});
```
That's it! You can do the same thing for almost any entity to spawn it into the world.

Now that you know how to spawn entities, set blocks and manipulate the world, we can start to fully mod Minecraft and add custom blocks, items and more. Next time, we'll learn how to add custom creative tabs.