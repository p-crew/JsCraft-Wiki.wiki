Item related functions and variables are split up into several classes.

***

### CreativeTabs
The `CreativeTabs` class is used to represent creative tabs. You can use it for both standard creative tabs as well as for creating your own.
``` javascript
// the following are all valid CreativeTabs'
CreativeTabs.ALL_SEARCH;
CreativeTabs.BLOCK;
CreativeTabs.BREWING;
CreativeTabs.COMBAT;
CreativeTabs.DECORATIONS;
CreativeTabs.FOOD;
CreativeTabs.INVENTORY;
CreativeTabs.MATERIALS;
CreativeTabs.MISC;
CreativeTabs.REDSTONE;
CreativeTabs.TOOLS;
CreativeTabs.TRANSPORT;

// you can also create new creative tabs like this (name is the name of the tab and item is the item that is its icon)
new CreativeTabs(name, item);
```

***

### Items
The `Items` class is used to 