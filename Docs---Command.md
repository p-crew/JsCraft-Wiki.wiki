Command related functions are split up into 3 classes - `Command`, `CommandRegistry`, and `CommandSender`.

***

### CommandSender
The `CommandSender` class represents an entity that has sent a command, containing functions to find out information about the entity.
``` javascript
// returns the name of the sender
sender.getName();

// returns the sender as an entity (can return null)
sender.getEntity();

// sends the given ChatMessage to the sender
sender.sendMessage(chatMessage);

// returns the position of the sender
sender.getPosition();

// returns the world that the sender is in
sender.getWorld();
```

***

### CommandRegistry
The `CommandRegistry` class is used to register commands with JsCraft. It only contains 1 function.
``` javascript
// registers the given command with JsCraft
CommandRegistry.registerCommand(command);
```

***

### Command
The `Command` class is used to create and represent a Minecraft command.
``` javascript
// you can create commands like this - passing in a JavaScript object (no fields are optional)
new Command({
    // the name of the command (used like '/<commandName>')
    name : commandName,
    
    // a function to return the usage of the function (can be based on the sender)
    getUsage: function(sender) {
        // MUST return a string detailing how to use the command
        return "/<commandName>";
    },
    
    // a function to process the command (takes the command sender and an array of the arguments given)
    process : function(sender, args) {}
});

// returns the name of the command
command.getName();

// returns the usage of the command for the given player
command.getUsage(player);
```