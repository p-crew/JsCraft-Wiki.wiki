Command related functions are split up into 3 classes - `Command`, `CommandRegistry`, `CommandSender`.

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