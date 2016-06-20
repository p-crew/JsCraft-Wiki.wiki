The chat functions are split up into several different classes, each listed below.

***

### Chat
The `Chat` class is used to send chat messages to either a specific player or everyone on the server.
``` javascript
// sends a message to everyone on the server
// takes 1 argument - message which is a ChatMessage
Chat.sendToAll(message);

// sends a message to the specified player
// takes 2 arguments - message which is a ChatMessage and player which is a Player
Chat.sendToPlayer(message, player);
```

***

### ChatMessage
The `ChatMessage` class stores a chat message and its styling information.
``` javascript
// ChatMessage takes 1 argument to create - the message it will store
// the message can contain formatting from ChatColour and will adjust the styling accordingly
var ChatMessage = new ChatMessage("message here");
```

***

### ChatColour
The `ChatColor` class stores all of the different styling codes that can be used with `ChatMessage`.
``` javascript
// the following are all valid members of ChatColour
ChatColour.AQUA;
ChatColour.BLACK;
ChatColour.BLUE;
ChatColour.BOLD; // can be used along with a colour
ChatColour.DARK_AQUA;
ChatColour.DARK_BLUE;
ChatColour.DARK_GREY;
ChatColour.DARK_GREEN;
ChatColour.DARK_PURPLE;
ChatColour.DARK_RED;
ChatColour.GOLD;
ChatColour.GREY;
ChatColour.GREEN;
ChatColour.ITALIC; // can be used along with a colour
ChatColour.LIGHT_PURPLE;
ChatColour.OBFUSCATED; // makes all of the characters change randomly
ChatColour.RED;
ChatColour.RESET; // resets all of the styling beyond this point
ChatColour.STRIKETHROUGH; // can be used along with a colour
ChatColour.UNDERLINE; // can be used along with a colour
ChatColour.WHITE;
ChatColour.YELLOW;
```