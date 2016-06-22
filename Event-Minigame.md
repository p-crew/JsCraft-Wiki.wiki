Today we'll be going over events in a bit more detail as well as the `Time` class ([documentation here](https://github.com/pcr3w/JsCraft-Wiki/wiki/Docs---Time)) and will make a minigame in doing so. If you haven't looked at the documentation for chat then I [recommend you do](https://github.com/pcr3w/JsCraft-Wiki/wiki/Docs---Chat), as we'll be using functions you may not know yet.

***

First of all, you're going to need to have your mod to edit. If you followed the previous tutorial, then it should look something like this:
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
    }
});

// all mods have to be registered like this if you want them to be loaded
ModRegistry.registerMod(tutorialMod);
```
Get rid of the event handler code, as we'll be rewriting it today.

Before we start the planning, we need to go over events in a little bit more detail. Events are created for nearly everything that happens in Minecraft; players joining, entities being created, blocks being destroyed, etc. JsCraft allows you to intercept these events and manipulate, adding your own code to the event or even cancelling it altogether. You do this by registering an event handler to handle a specific event. Generally, you do it like this:
``` javascript
EventBus.register(Events.EVENT_ID_HERE, function() {
    // this is where you handle the event
});
```
The `EVENT_ID_HERE` is replaced by the id of the event you want to handle - for instance `ON_PLAYER_JOIN` for when a player joins. You can find a full list [here](https://github.com/pcr3w/JsCraft-Wiki/wiki/Docs---Event). Now that we've gone over events, lets briefly cover the `Time` class.
The `Time` class is used to alter the execution of your mod, either by pausing it or running parts in a different thread. We'll be doing both today. Hopefully, the following elaborates a little bit more on this:
``` javascript
// 'wait' pauses your program for the given number of milliseconds
Time.wait(1000);

// here, we'll run a function in a different thread
Time.thread(function() {
    // all of this code is run alongside the rest of your mod
    
    // we can pause the execution of this thread with 'wait'
    Time.wait(200);
    
    // this thread is now 200 milliseconds behind the main thread of the mod!
    // this will be shown after the 'Outside thread' message
    Chat.sendToAll(new ChatMessage("In thread"));
});

// this will be shown before the 'In thread' message
Chat.sendToAll(new ChatMessage("Outside thread"));
```
Now that you know a bit more about the `Time` class and handling events, we can make a small game out of it. We'll be making a minigame in which the user has to kill as many entities as possible in 1 minute. This may seem fairly simple, but later on in this series, we'll be expanding on it.
First of all, we need to setup several variables to keep track of the current game state (running and not running) and the number of kills. This will go in the `init` section of the mod.
``` javascript
var gameRunning = false;
var numberOfKills = 0;
```
We then need to make the game start when the player joins. To do this, we'll add an event listener and create a countdown.
``` javascript
// register the event listener
EventBus.register(Events.ON_PLAYER_JOIN, function(event) {
    Chat.sendToAll(new ChatMessage("Game starts in 5!"));
    // wait 1 second
    Time.wait(1000);
    Chat.sendToAll(new ChatMessage("Game starts in 4!"));
    Time.wait(1000);
    Chat.sendToAll(new ChatMessage("Game starts in 3!"));
    Time.wait(1000);
    Chat.sendToAll(new ChatMessage("Game starts in 2!"));
    Time.wait(1000);
    Chat.sendToAll(new ChatMessage("Game starts in 1!"));
    Time.wait(1000);
    Chat.sendToAll(new ChatMessage("Go!!!"));
    
    // keep track of the game being run
    gameRunning = true;
});
```
We'll then want to add another event listener to keep track of the entity deaths. We only want this to be updated if the game is running though.
``` javascript
EventBus.register(Events.ON_ENTITY_DEATH, function(event) {
    // if the game is running
    if(gameRunning) {
        // increment the kill count
        numberOfKills++;
    }
});
```
This will work, but it won't end because we haven't set `gameRunning` to `false` anywhere. To do this, we'll need to go back to the `ON_PLAYER_JOIN` listener and add the following:
``` javascript
// create a new thread to wait for 60 seconds and then end the game
Time.thread(function() {
    // wait 60 seconds
    Time.wait(60000);
    // set the game to finished
    gameRunning = false;
    
    // display the number of kills
    Chat.sendToAll(new ChatMessage("Game over! You killed " + numberOfKills + " entities!"));
});
```
This adds a new thread which waits for 60 seconds before ending the game and telling the player how many entities they killed.
That's it! You've now made a minigame using JsCraft! If you've had any problems, look at the code below - yours should look similar.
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
		var gameRunning = false;
		var numberOfKills = 0;
		
		// register the event listener
		EventBus.register(Events.ON_PLAYER_JOIN, function(event) {
			Chat.sendToAll(new ChatMessage("Game starts in 5!"));
			// wait 1 second
			Time.wait(1000);
			Chat.sendToAll(new ChatMessage("Game starts in 4!"));
			Time.wait(1000);
			Chat.sendToAll(new ChatMessage("Game starts in 3!"));
			Time.wait(1000);
			Chat.sendToAll(new ChatMessage("Game starts in 2!"));
			Time.wait(1000);
			Chat.sendToAll(new ChatMessage("Game starts in 1!"));
			Time.wait(1000);
			Chat.sendToAll(new ChatMessage("Go!!!"));
			
			// keep track of the game being run
			gameRunning = true;
			
			Time.thread(function() {
				// wait 60 seconds
				Time.wait(60000);
				// set the game to finished
				gameRunning = false;
				
				// display the number of kills
				Chat.sendToAll(new ChatMessage("Game over! You killed " + numberOfKills + " entities!"));
			});
		});
		
		EventBus.register(Events.ON_ENTITY_DEATH, function(event) {
			// if the game is running
			if(gameRunning) {
				// increment the kill count
				numberOfKills++;
			}
		});
    }
});

// all mods have to be registered like this if you want them to be loaded
ModRegistry.registerMod(tutorialMod);
```
For a challenge, try to rewrite the mod and simplify parts of the code - i.e the countdown could be in a `for` loop. Next time, we'll be covering how to manipulate the world by placing blocks.