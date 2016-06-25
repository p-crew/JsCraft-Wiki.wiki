Block related functions and variables are split up into several key classes.

***

### BlockPos
The `BlockPos` class is used to store positions. It holds an `x`, `y`, and `z` coordinate, along with functions to manipulate them.
``` javascript
// creating a BlockPos takes three numbers: the x, y and z coordinates
new BlockPos(x, y, z);

// returns the x coordinate
position.getX();

// returns the y coordinate
position.getY();

// returns the z coordinate
position.getZ();

// adds the given coordinates to the stored coordinates and returns itself for chaining
position.add(x, y, z);

// moves the BlockPos down 1 block
position.down();

// moves the BlockPos down 'n' number of blocks
position.down(n);

// moves the BlockPos up 1 block
position.up();

// moves up BlockPos up'n' number of blocks
position.up(n);

// moves the BlockPos north 1 block
position.north();

// moves the BlockPos north 'n' number of blocks
position.north(n);

// moves the BlockPos south 1 block
position.south();

// moves the BlockPos south 'n' number of blocks
position.south(n);

// moves the BlockPos east 1 block
position.east ();

// moves the BlockPos east 'n' number of blocks
position.east (n);

// moves the BlockPos west 1 block
position.west();

// moves the BlockPos west 'n' number of blocks
position.west(n);
```

***

### Blocks
The `Blocks` class can be used to get blocks. For example, to specify what block to place in the world.
``` javascript
// returns the Minecraft block with the given ID
Blocks.get(blockID);

// returns the block registered to JsCraft with the given id
Blocks.getCustom(blockID);

// returns the block with the given id belonging to the mod with the given mod id
Blocks.get(modID, blockID);
```

***

### BlockRegistry
The `BLockRegistry` class can be used to register your own blocks with JsCraft. To learn more, you may want to look at the examples and/or tutorials.
``` javascript
// this registers the given block with the id provided - note that textures used must have the same name
BlockRegistry.registerBlock(block, blockID);
```

***

### Material
The `Material` class is used to represent block materials. It can be used to set the material of a block.
``` javascript
// the following are all of the valid block materials
Material.AIR;
Material.ANVIL;
Material.BARRIER;
Material.CACTUS;
Material.CAKE;
Material.CARPET;
Material.CIRCUITS;
Material.CLAY;
Material.CLOTH;
Material.CORAL;
Material.CRAFTED_SNOW;
Material.DRAGON_EGG;
Material.FIRE;
Material.GLASS;
Material.GOURD;
Material.GRASS;
Material.GROUND;
Material.ICE;
Material.IRON;
Material.LAVA;
Material.LEAVES;
Material.PACKED_ICE;
Material.PISTON;
Material.PLANTS;
Material.PORTAL;
Material.REDSTONE_LIGHT;
Material.ROCK;
Material.SAND;
Material.SNOW;
Material.SPONGE;
Material.TNT;
Material.VINE;
Material.WATER;
Material.WEB;
Material.WOOD;


// each material also has the following functions

// returns true if the material blocks light, false otherwise
material.blocksLight();

// returns true if the material blocks movement, false otherwise
material.blocksMovement();

// returns true if the material can burn, false otherwise
material.canBurn();

// returns true if the material is a liquid, false otherwise
material.isLiquid();

// returns true if the material is opaque, false otherwise
material.isOpaque();

// returns true if the material can be replaced, false otherwise
material.isReplaceable();

// returns true if the material is solid, false otherwise
material.isSolid();

// returns true if the material doesn't require a tool to be mined, false otherwise
material.isToolNotRequired();
```