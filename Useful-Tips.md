On this page, you'll be able to find small, useful snippets of code that can make working with mods a lot easier.

***

### Accessing Java libraries and classes
```javascript
// Java.type(className) can be used to access Java classes, allowing you to call methods provided by Java libraries
var Robot = Java.type("java.awt.Robot");

// the class can then be instantiated using the name you gave it (Robot in this case)
var myRobot = new Robot();

// methods and fields can be accessed from the new instance
myRobot.mouseMove(100, 100);
```

### Casting objects
```javascript
// objects can be casted (forced into being a compatible class type) by using Type.cast
// this takes the object to be casted and the class that it is to be casted to
var instance = Type.cast(superClassInstance, SubClass);
```