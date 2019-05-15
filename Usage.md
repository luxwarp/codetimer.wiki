To use CodeTimer in your NodeJS project you first install it.
Then import it in the files you want to time test code.

```javascript
const CodeTimer = require('codetimer')                          //import CodeTimer module

const ct = new CodeTimer()                                      //Create new object from class.
```

Then you can access the functions
```javascript
ct.start() //start timer.
         //run some code you want to time
ct.stop() //Stop timer.

console.log(ct.getTime())     //to print out the time it took between start and stop functions.
```