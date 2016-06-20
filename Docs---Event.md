Event handling is split up into many different classes that represent individual events. The classes representing events inherit the functions from their parents.

***

### The Event Tree
The current tree of events is as follows - each event inherits the functions of the events that it is in a sub-list of. the name after certain events is the id that is used for it. For example, `PlayerJoinEvent` has the id `ON_PLAYER_JOIN`, so to register for it, you use `Events.ON_PLAYER_JOIN`

* `Event`
  * `PlayerEvent`
    * `PlayerChangeDimensionEvent` - ` ON_PLAYER_CHANGE_DIMENSION`
    * `PlayerCraftItemEvent` - `ON_PLAYER_CRAFT_ITEM`
    * `PlayerJoinEvent` - `ON_PLAYER_JOIN`
    * `PlayerLeaveEvent` - `ON_PLAYER_LEAVE`
    * `PlayerPickUpItemEvent` - `ON_PLAYER_PICKUP_ITEM`
    * `PlayerRespawnEvent` - `ON_PLAYER_RESPAWN`
    * `PlayerSmeltItemEvent` - `ON_PLAYER_SMELT_ITEM`
  * `LivingEvent`
    * `EntityAttackEvent` - `ON_ENTITY_ATTACKED`
    * `EntityDeathEvent` - `ON_ENTITY_DEATH`
    * `EntityDropEvent` - `ON_ENTITY_DROP`
    * `EntityExperienceDropEvent` - `ON_ENTITY_EXPERIENCE_DROP`
    * `EntityFallEvent` - `ON_ENTITY_FALL`
    * `EntityHurtEvent` - `ON_ENTITY_HURT`
    * `EntityJumpEvent` - `ON_ENTITY_JUMP`
    * `EntitySpawnEvent` - `ON_ENTITY_SPAWN`
  * `WorldEvent` - `ON_WORLD_LOAD` (an exception as it isn't just a base class - it is used for some events)

***

### Events
The `Events` class contains the event ids that are needed to register an event-handler.
``` javascript
// these are all of the valid event ids (explained under the 'Event Tree' section)
Events.ON_WORLD_LOAD;
Events.ON_PLAYER_JOIN;
Events.ON_PLAYER_PICKUP_ITEM;
Events.ON_PLAYER_CRAFT_ITEM;
Events.ON_PLAYER_SMELT_ITEM;
Events.ON_PLAYER_CHANGE_DIMENSION;
Events.ON_PLAYER_LEAVE;
Events.ON_PLAYER_RESPAWN;
Events.ON_ENTITY_JUMP;
Events.ON_ENTITY_ATTACKED;
Events.ON_ENTITY_DEATH;
Events.ON_ENTITY_DROP;
Events.ON_ENTITY_EXPERIENCE_DROP;
Events.ON_ENTITY_FALL;
Events.ON_ENTITY_HURT;
Events.ON_ENTITY_SPAWN;
```

***

### EventBus
The `EventBus` class is used to register functions to handle events. It only contains one function - the `register` function.
``` javascript
// the register function takes an event id (listed above) and a handler function
// the handler function has to take in an event as an argument - the event passed in matches the event described by the event id
EventBus.register(Events.ON_ENTITY_DEATH, function(event) {
    // event handling code here
});
```

***

### Event
The `Event` class is the base class for all events. It contains several functions to help cancel the event
``` javascript
// returns a boolean to say whether the event can be cancelled
event.isCancelable();

// takes a boolean and if true, cancels the event
event.setCancelled(true);

// cancels the event
event.cancel();

// returns a boolean to say whether the event has been cancelled or not
event.isCancelled();
```

***

### PlayerEvent
The `PlayerEvent` is the base class for all player-related events. It only contains one function of its own - `getPlayer()`.
``` javascript
// returns the player that is the subject of this event
playerEvent.getPlayer();
```

***

### LivingEvent
The `LivingEvent` class is the base class for all entity-related events. It only contains one function of its own - `getEntity()`.
``` javascript
// returns the entity that is the subject of this event (an EntityLivingBase)
livingEvent.getEntity();
```

### WorldEvent
The `WorldEvent` class is the base for all world-related events as well as being used for some events itself. It only contains one function of its own - `getWorld()`.
``` javascript
// returns the world that is the subject of this event
worldEvent.getWorld();
```