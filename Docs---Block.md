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

// moves up BlockPos up 'n' number of blocks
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
position.east();

// moves the BlockPos east 'n' number of blocks
position.east(n);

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

// this registers the given crop with the id provided - crops need several textures to represent the various stages of growth
BlockRegistry.registerCrop(crop, cropID);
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

***

### BlockSound
The `BlockSound` class represents the sound of a Minecraft block and can be used to set the sound of custom blocks.
``` javascript
// these are all of the valid block sounds
BlockSound.ANVIL;
BlockSound.CLOTH;
BlockSound.GLASS;
BlockSound.GRASS;
BlockSound.GRAVEL;
BlockSound.LADDER;
BlockSound.METAL;
BlockSound.PISTON;
BlockSound.SAND;
BlockSound.SNOW;
BlockSound.STONE;
BlockSound.WOOD;
```

***

### Block
The `Block` class represent block types in Minecraft and can be used to create your own block.
``` javascript
// you can create your new blocks like this, passing in a JavaScript object (all of the fields are optional)
new Block({
    // the Material that this block has
    material : blockMaterial,
    
    // whether this block can be collided with - false if the players should fall through it
    solid : true,

    // the id of the tile entity that this block has - use for more complex blocks as tile entities can store NBT
    tileEntity : "tileEntityID",
    
    // a function to be called when the block is added to the world (takes the world and position it is placed in)
    onAdded : function(world, position) {},
    
    // a function to be called when the block is clicked by a player (takes the world, block position and the player that clicked it)
    onClick : function(world, position, player) {},
    
    // a function to be called when an entity collides with the block (takes the world, block position and the entity that collided with it)
    onCollide : function(world, position, entity) {},
    
    // a function to be called when the block is right clicked (takes the world, block position and the player that right clicked it)
    onActivated : function(world, position, player) {
        // return true to cancel further processing, false otherwise
        return false;
    },
    
    // a function to be called when the block is placed (takes the world, block position, the living entity that placed it and the itemstack that it was a part of)
    onPlaced : function(world, position, livingEntity, itemstack) {},
    
    // a function to say whether the block is an opaque cube
    isOpaqueCube : function() {
        // return false to have transparent textures and change the block size, false otherwise
        return true;
    },
    
    // a function to get the indirect power that this block is providing
    getWeakPower : function(blockPos) {
        // return the weak power of the block (0 to 15)
        return 15;
    }

    // a function to get the direct power that this block is providing
    getStrongPower : function(blockPos) {
        // return the strong power of the block (0 to 15)
        return 15;
    },
    
    // called when the block ticks or is updated
    onUpdate : function(world, blockPos) {},
    
    // called whenever a neighbour block updates
    onNeighborBlockChange : function(world, blockPos, neighbourBlock) {}
});

// sets the name of the block in the registry manually - returns the block to allow chaining
block.setRegistryName(name);

// sets the resistance of the block - returns the block to allow chaining
block.setResistance(resistance);

// manually sets the unlocalised name of the block - returns the block to allow chaining
block.setUnlocalisedName(name);

// sets how much light the block gives off - returns the block to allow chaining
block.setLightLevel(level);

// sets how much light the block lets through - returns the block to allow chaining
block.setLightOpacity(opacity);

// makes the block unbreakable (in survival) - returns the block to allow chaining
block.setUnbreakable();

// sets the creative tab of the block - returns the block to allow chaining
block.setCreativeTab(tab);

// sets the hardness of the block - returns the block to allow chaining
block.setHardness(hardness);

// sets the slipperiness of the block - returns the block to allow chaining
block.setSlipperiness(slipperiness);

// sets whether the block can be replaced during world-gen - returns the block to allow chaining
block.setReplaceable(replaceable);

// sets the largest number of items this block will drop - returns the block to allow chaining
block.setMaxDrop(amount);

// sets the smallest number of items this block will drop - returns the block to allow chaining
block.setMinDrop(amount);

// sets the item that this block will drop - returns the block to allow chaining
block.setDrop(item);

// sets the sound of the block to the given BlockSound - returns the block to allow chaining
block.setSound(blockSound);

// returns true if the block is translucent, false otherwise
block.isTranslucent();

// returns true if the block looks opaque, false otherwise
block.isVisuallyOpaque();

// returns true if the block can be collided with, false otherwise
block.isCollidable();

// returns true if the block is a full block, false otherwise
block.isFullBlock();

// returns true if the block is a full cube, false otherwise
block.isFullCube();

// returns true if the block is a flowerpot, false otherwise
block.isFlowerPot();

// returns true if the block is a normal cube, false otherwise
block.isNormalCube();

// returns the material of the block
block.getMaterial();

// returns a number representing how slippery the block is
block.getSlipperiness();

// returns true if the block provides power, false otherwise
block.providesPower();

// returns true if the block ticks randomly, false otherwise
block.ticksRandomly();

// drops the given amount of xp at the block position given in the world
block.setXpDrop(world, position, xp);

// gets the colour of the block as a single number (only works with some blocks)
block.getColour();

// returns the creative tab that this block is in
block.getCreativeTab();

// returns this block as an item
block.getItem();

// returns a value representing how much light the block lets through
block.getLightOpacity();

// returns a value representing how much light the block gives off
block.getLightValue();

// returns the block's localised name
block.getLocalisedName();

// returns the block's unlocalised name
block.getUnlocalisedName();

// returns the block's name in the registry
block.getRegistryName();
```

***

### Crop
The `Crop` object has all of the functions and parameters of `Block` but also has it's own.
``` javascript
// creates a new crop with the given parameters - all are optional and many are inherited from Block
new Crop({
    // all of the Block parameters here

    // the item that is a seed for this crop - placing the crop when the item is used is up to the user to implement
    seed : seedItem,

    // the item that is this crop - used for drops (for example, the wheat item in Minecraft)
    crop : cropItem,
    
    // called to check whether the crop can be placed on a block
    canPlaceOn : function(block) {
        // return true if the crop can be placed on the given block
        return true;
    }
});
```

***

### TileEntity
Tile entities are hidden entities attached to blocks that update every tick and can store custom NBT data. They're used to add more complex features to blocks.
``` javascript
// creates a new tile entity with the given parameters - all are optional
new TileEntity({
    // this function is called to initiate the tile entity when it is first added
    init : function(world, blockPos, nbt) {},
    
    // this function is called every tick to update the tile entity
    update : function(age, world, blockPos, nbt) {}
});
```

***

### TileEntityRegistry
The `TileEntityRegistry` is used to register tile entities with a specific ID.
``` javascript
// registers the given tile entity with the id provided
TileEntityRegistry.registerTileEntity(tileEntity, tileEntityId);
```