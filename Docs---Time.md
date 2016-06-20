Time management and program flow in JsCraft is achieved by using the `Time` class. It contains several functions that you can use to measure and alter the execution time of your mod.

***

### Time
The `Time` class is currently the only class used for this purpose in JsCraft. It has three functions, all of which are demonstrated below.
``` javascript
// returns a number in milliseconds that you can use to measure elapsed time
Time.getTimePoint();

// pauses the execution of your mod for the given number of milliseconds (1000 milliseconds = 1 second)
Time.wait(milliseconds);

// runs the given function in a new thread (calling 'wait' in this new thread only pauses the new thread, not the whole mod)
Time.thread(function() {
    // your code here
});
```