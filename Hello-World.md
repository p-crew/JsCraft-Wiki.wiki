# Hello World
Today, we'll be writing your very first mod for Minecraft and will go over the basics that you need to know.

First of all, you'll be needing a working JsCraft environment - click [here](https://github.com/pcr3w/JsCraft-Wiki/wiki) if you haven't set that up already. Once you've successfully installed JsCraft, create a new folder in _js/mods_ called _Tutorial_ or any other name you want.
![](http://i.imgur.com/zwtyW3T.png)

***

Then, you're going to want to create a mod file so that you can start writing your mod. You can name it anything you want, but it's a good idea to end it with _js_, for example, I've called mine _Tutorial.js_.
![](http://i.imgur.com/ghTqDIo.png)

***

To start writing your mod, it's a good idea to have a nice program to edit it in. I use [FlashDevelop](http://www.flashdevelop.org/), but you could really use anything - even Notepad (I wouldn't recommend it though). When you have a suitable program, open up your new mod file and type the following to create the basic template of all mods:
``` javascript
// to create a mod, you create a new Mod object and register it
var tutorialMod = new Mod({
    // I'll call this mod 'Our first mod' but you can name it anything 
    name : "Our first mod",
    // the version is only to help the user tell what version of the mod they're using - it doesn't affect anything else
    version : "1.0",
    // put your name (or names if multiple people are working on the mod) here
    author : "pcr3w",
    
    // the init function gets called to setup your mod - treat it as if it is the global scope
    init : function() {
        // mod code here!
    }
});

// all mods have to be registered like this if you want them to be loaded
ModRegistry.registerMod(tutorialMod);
```
Hopefully you can tell what all of this does - it just creates a new mod and registers it with the given details. If you run Minecraft now and type `/js mods`, your mod should appear in green, like this:
![](http://i.imgur.com/9XcbqQy.png)
So, so far we've loaded a mod into Minecraft but it doesn't actually do anything. In the `init` function, we'll write some code to say hello to the user when they join a world. To do this though, you'll need to know about events. Events represent in-game events and with JsCraft, we can listen for them and run code whenever they happen. Below is an example of adding functionality to our mod (write this in the `init` function of your mod).
``` javascript
// we need to register a function to listen for the event - this function takes the event as a parameter
// in this case, event is a PlayerJoinEvent and contains a `getPlayer` function
// different events have different functions though, so be careful you know what an event contains before you register
EventBus.register(Events.ON_PLAYER_JOIN, function(event) {
    // we can get the player that joined like this
    var player = event.getPlayer();
    
    // chat messages have to be created like this
    // you can add colour by using the ChatColour object
    // the player's name is returned by the function getName()
    var chatMessage = new ChatMessage(ChatColour.AQUA + "Welcome, " + player.getName());

    // you can send the message like this
    // or you could do Chat.sendToPlayer(chatMessage, player);
    player.sendChatMessage(chatMessage);
});
```
If you save this and run Minecraft, when you join you should be greeted by (with your name, not `pcr3w`):
![](http://i.imgur.com/uyaZInk.png)
That's it! You've made your first Minecraft mod! If you would like to learn more about [Events](https://github.com/pcr3w/JsCraft-Wiki/wiki/Docs---Event) or [Chat](https://github.com/pcr3w/JsCraft-Wiki/wiki/Docs---Chat), then follow the links. Next time, we'll be going over events in more detail and will make a minigame.