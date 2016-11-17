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

// the plugin manager can store anything, but I'll be storing a JavaScript object
// (nameCompatibility is the id)
PluginManager.store("nameCompatibility", {
    // an array to store the list of registered names
    names : [],
    // a function to register the name with our list
    registerName : function(name) {
        this.names.append(name);
    },
    // a function to check if a name has been used
    isRegistered : function(name) {
        // true if the array contains the name provided
        return !(this.names.indexOf(name) == -1);
    }
});
```