JsCraft has a built in plugin system that allows JavaScript mods to provide capability for other mods through the use of a shared storage area. This means that your mods can interface with other mods in a way that is compatible with them.

***

To start off with, we will be making a plugin that provides the ability to check if a name for an item/block/etc has already been used. Before we write the plugin, you'll need to make sure that your mod is set up correctly. When registering plugins, a function other than `init` is used; instead, `preinit` is used. The template looks something like this:
```javascript
var nameCompatibilityPlugin = new Mod({
    // if your mod is purely a single plugin, I recommend that you add '(Plugin)' to the end of the name
    name : "Name Compatibility (Plugin)",
    // this is exactly the same as a normal mod
    version : "1.0",
    // this is the same as well
    author : "pcr3w",

    // this function is the only difference between a plugin and a mod
    // both preinit and init can exist at the same time, so you can make a plugin fused with a mod
    // remember that preinit is used to register plugins - more than one plugin can be registered by a single mod
    preinit : function() {
        // plugin registry happens here
    }
});

ModRegistry.registerMod(nameCompatibilityPlugin);
```

Now that we have that out of the way, we can make the actual plugin. Plugins are added using the `store` method of the `PluginRegistry` and an ID is required that allows the plugin to be accessed (I'll be using '`nameCompatibility`').
```javascript
// this should all be in preinit

// create a new function to act as the checker class
var NameCompatibilityChecker = (function() {
    // an array to store the list of registered names
    this.names = [];
		    
    // a function to register the name with our list
     this.registerName = function(name) {
        this.names[this.names.length] = name;
    }
		    
    // a function to check if a name has been used
    this.isRegistered = function(name) {
        // true if the array contains the name provided
    return !(this.names.indexOf(name) == -1);
    }
});
		
// instantiate the checker and store it
// the plugin manager can store anything, but I'll be storing a JavaScript object
PluginManager.store("pcr3w.nameCompatibility", new NameCompatibilityChecker());
```

Now that the plugin has been stored, we can load and use it at runtime. Below is an example of how this plugin could be used that outlines how to load plugins.
```javascript
// all of this should be in the init method

// we can load the plugin by using it's ID
var compatibilityChecker = PluginManager.load("pcr3w.nameCompatibility");

// all of the functions from the checker can be accessed
compatibilityChecker.registerName("This name is now registered!");

// this will be true :)
var registered = compatibilityChecker.isRegistered("This name is now registered!");
```

You now know how to load and store plugins! This should come in handy if you ever want to use a JsCraft mod API or if you want to provide an API of your own. Next time, I'll be teaching you how to add localisation to your mods.