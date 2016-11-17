These are the basic templates for all mods (they're both the same). Replace the relevant details with your own.

***

```javascript
ModRegistry.registerMod(new Mod({
    name : "Sample Mod",
    version : "1.0",
    author : "pcr3w",

    preinit : function() {
        // register plugins here
    }
}));
```

***

```javascript
var pluginMod = new Mod({
    name : "Sample Mod",
    version : "1.0",
    author : "pcr3w",

    preinit : function() {
        // register plugins here
    }
});
```

ModRegistry.registerMod(mod);