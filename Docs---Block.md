Block related functions and variables are split up into several key classes.

***

### BlockPos
The `BlockPos` class is used to store positions. It holds an `x`, `y, and `z` coordinate, along with functions to manipulate them.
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