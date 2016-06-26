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