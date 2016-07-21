World related functions are split up into 2 classes - `World` and `WorldProvider`.

***

### WorldProvider
The `WorldProvider` class contains functions to get information about the world.
``` javascript
// sets the current dimension
provider.setDimension(dimension);

// sets the world's spawn point to the given BlockPos
provider.setSpawnPoint(blockPos);

// sets the world's time (like '/time set <time>' in Minecraft)
provider.setTime(time);

// resets the weather
provider.resetWeather();

// returns true if the player can respawn in the current dimension, false if not
provider.canPlayerRespawnHere();

// returns true if water gets vaporised in the current dimension, false if not
provider.doesWaterVaporise();

// returns the name of the current dimension
provider.getDimensionName();

// returns the dimension ID of the current dimension
provider.getDimensionID();

// returns a randomised BlockPos based around the spawn point
provider.getRandomisedSpawnPoint();

// returns the spawn point
provider.getSpawnPoint();

// returns the world's seed
provider.getSeed();

// returns true if it's daytime, false if not
provider.isDaytime();

// returns the current world time
provider.getTime();
```

***

### World
The `World` class contains the majority of the world-related functions.
``` javascript

// removes the tile entity at the given position
world.removeTileEntity(x, y, z);

// removes the tile entity at the given position
world.removeTileEntity(blockPos);

// returns the tile entity at the given position
world.getTileEntity(x, y, z);

// returns the tile entity at the given position
world.getTileEntity(blockPos);

// returns true if the block at the given BlockPos is being powered, false if not
world.isBlockPowered(pos);

// returns how much power the block at the given BlockPos is recieving
world.getBlockPower(pos);

// returns the WorldProvider of this world
world.getProvider();

// spawns the given entity in the world
world.spawnEntity(entity);

// adds the given lightning bolt to the world
world.addLightning(lightningBolt);

// returns the world's spawn point as a BlockPos
world.getSpawnPoint();

// destroys the block at the given coordinates and drops it if 'dropBlock' is true
world.destroyBlock(x, y, z, dropBlock);

// destroys the block at the given BlockPos and drops it if 'dropBlock' is true
world.destroyBlock(pos, dropBlock);

// returns the block at the given BlockPos
world.getBlock(pos);

// returns the block at the given coordinates
world.getBlock(x, y, z);

// sets the block at the given BlockPos to the block provided
world.setBlock(pos, block);

// sets the block at the given coordinates to the block provided
world.setBlock(x, y, z, block);

// sets all of the blocks between the two given BlockPos' to the block provided
world.setBlocks(fromPos, toPos, block);

// returns true if the block at the given BlockPos can see the sky, false if not
world.canBlockSeeSky(pos);

// sets the block at the given BlockPos to air
world.setBlockToAir(pos);

// sets the block at the given coordinates to air
world.setBlockToAir(x, y, z);

// returns true if it is daytime, false if not
world.isDaytime();

// returns true if it's raining, false if not
world.isRaining();

// returns the current world time
world.getWorldTime();

// returns the total world time
world.getTotalWorldTime();

// returns the seed of the world
world.getSeed();

// returns the player in the world with the provided name
world.getPlayer(name);

// returns the player in the world with the provided UUID
world.getPlayer(uuid);

// gets the current phase of the moon (an int)
world.getMoonPhase();

// summons an explosion caused by the given entity, at the given coordinates, with the provided strength and displays smoke if 'smoke' is true
world.createExplosion(entity, x, y, z, strength, smoke);

// summons an explosion at the given coordinates, with the provided strength and displays smoke if 'smoke' is true
world.createExplosion(x, y, z, strength, smoke);

// summons an explosion caused by the given entity, at the given BlockPos, with the provided strength and displays smoke if 'smoke' is true
world.createExplosion(entity, pos, strength, smoke);

// summons an explosion at the given BlockPos, with the provided strength and displays smoke if 'smoke' is true
world.createExplosion(pos, strength, smoke);

// returns true if the code running is on the client side (use to only do certain actions on the server side)
world.isRemote();

// returns a list of all of the players in the world
world.getPlayerEntities();

// returns a list of all of the loaded entities in the world
world.getLoadedEntities();
```