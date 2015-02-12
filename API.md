# API
 - [PromiseTask](#PromiseTask)(alias: TaskDependency)
    - [Public properties](#Public properties)
      - [id](#id)
      - [dependencies](#dependencies)
      - [task](#task)
      - [globalArgs](#globalArgs)
    - [Prototyped methods](#prototyped-methods)
      - [run](#run)
 - [PromiseTaskContainer](#PromiseTaskContainer)
    - [Prototyped methods](#prototyped-methods<2>)
 - [PromiseTaskManager](#PromiseTaskManager)
 - [CLI](#CLI)

## PromiseTask (alias: TaskDependency)
**Summary:** A PromiseTask is the building block of ptr.  A task should be generically thought of as "a unit of work", where its main usage tends to revolve around build processes.  It has a string id from which the CLI can call it by, a list of PromiseTask dependencies if any, a globalArgs object intended to store command line arguments, and a task function which may return either a value or a promise.

###Public properties
####id
What it's for:  
An id is necessary in order to match a PromiseTask with a commandline string.  This is also why it must be unique.

Syntax definition:  
Takes a string which must be unique within the scope of a task directory.  For sake of simplicity, a string must match the following regex for it to be considered a valid task id:
```
/^[a-z_][a-z0-9_]*$/i
```
If it doesn't match then an error is thrown

Example:  
```
var task1 = new PromiseTask()
    .id('task1');
```

####dependencies
What it's for:  
Dependencies allows a task to declare which tasks must finish prior to it running.  An added benefit of declaring dependencies is that ptr will check to make sure you don't have circular dependencies amongst your tasks.

Syntax:  
Takes one of the following  
1) A comma separated list of PromiseTasks
2) An array of PromiseTasks
3) A Lazy ArrayLikeSequence of PromiseTasks (internally I use Lazy.js)

If anything else is given, an error is thrown.

Example:  
```
var task1 = new PromiseTask()
    .id('task1');

var task2 = new PromiseTask()
    .id('task2')
    .dependencies(task1); // or [task1]
```

####task
What it's for:  
Pretty self explanatory, it's the work to be done.

Syntax:  
The task property should be passed a function which takes a resultsArray as its first and only argument, and either returns nothing, a value, or a promise of a value.  If returning a promise, then PromiseTasks which depend on it will only run once that promise is resolved.  Returned values get passed down into dependent tasks via the resultsArray

If you pass anything other than a function into the task parameter, an error will be thrown.

Examples:  
```
var task1 = new PromiseTask()
    .id('task1')
    .task(function() { 
        console.log('task1 ran'); 
        return 'woocha';
    });
var task2 = new PromiseTask()
    .id('task2')
    .dependencies(task1)
    .task(function(resultsArray) {
        // the resultsArray holds task results positionally respective of the dependencies order
        var msg = resultsArray[0];
        console.log("task2 ran, and task1 says: " + msg); 
    });

// prints
// task1 ran
// task2 ran, and task1 says: woocha
```

####globalArgs
What it's for:  
globalArgs is a generic name for an object intended to hold command line arguments made available to all tasks.  The reason I didn't call it 'commandLineArgs' is that the API is open for use programmatically, and not restricted to command line use.

Syntax:  
This property is intended as a getter.  See example below.

Note:  
Although nothing's stopping you from setting globalArgs yourself, realize this is just a local property that happens to be set by the PromiseTaskManager upon running a task.  The ProjectTaskManager is handed command line arguments, which it then assigns to every task within its TaskContainer.  The point is you should not expect globalArgs to be an object for tasks to talk among each other.  I couldn't think of a clean way to implement that behavior, but am not ruling out coding it in the future.

Example:
```
var task1 = new PromiseTask()
    .id('task1')
    .task(function() { 
        var env = this.globalArgs().env;
        console.log("task1 ran with 'env' = '" + env + "'");
    });
```
###Prototyped methods
####run
What it's for:  
This runs the PromiseTask, along with the chain of dependencies.

Syntax:  
The only special thing to note is that by calling this function manually, the task's globalArgs won't be magically set.

Example:  
```
var task1 = new PromiseTask()
    .id('task1')
    .task(function() { 
        console.log('task1 ran');
    });

task1.run();
// prints 'task1 ran'
```

## PromiseTaskContainer
###Prototyped methods<2>