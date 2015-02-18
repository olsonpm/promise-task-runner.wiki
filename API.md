# API
 - [Preface](#preface)
 - [PromiseTask](#promisetask-alias-taskdependency) (alias: TaskDependency)
   - [Public properties](#public-properties)
     - [id](#--id)
     - [dependencies](#--dependencies)
     - [task](#--task)
     - [globalArgs](#--globalargs)
   - [Prototyped methods](#prototyped-methods)
     - [run](#--run)
 - [TaskDependency](#taskdependency-alias-promisetask) (alias: PromiseTask)
 - [PromiseTaskContainer](#promisetaskcontainer)
   - [Public constants](#public-constants)
     - [CIRCULAR_ERROR_MESSAGE](#--circular_error_message)
   - [Prototyped methods](#prototyped-methods-1)
     - [addTask](#--addtask)
     - [addTasks](#--addtasks)
     - [getTask](#--gettask)
     - [gatherContainers](#--gathercontainers)
     - [checkForCircularDependencies](#--checkforcirculardependencies)
 - [PromiseTaskManager](#promisetaskmanager)
   - [Public properties](#public-properties-1)
     - [taskContainer](#--taskcontainer)
   - [Prototyped methods](#prototyped-methods-2)
     - [gatherTasks](#--gathertasks)
     - [runTask](#--runtask)
 - [CLI](#cli)
   - [Commands](#commands)
     - [run-task](#run-task)
     - [set-default-dir](#set-default-dir)
     - [get-default-dir](#get-default-dir)
     - [get-active-dir](#get-active-dir)

## Preface
The api should follow a very specific format.  Every constructor function (you can think of them as classes) contains a summary explaining its purpose.  Every public facing property and method should have a signature, an explanation of its purpose, non-obvious details if any, and an example.  If I missed information you feel should be here, please let me know.

This api uses function properties that act both as setters and getters.  By not passing any parameters, you will get the property (or by passing in 'undefined').  By passing in a value, you call it as a setter and 'this' will be returned.  Most all properties will start out as null, with the exception being a few properties that default to empty collections.

The cli section is only informational.  I've chosen to not open up the cli api as you can do everything you need via the existing classes.  The cli itself is a simple wrapper along with code to configure the task directory.

## PromiseTask (alias: TaskDependency)
**Summary:** A PromiseTask is the building block of ptr.  A task should be generically thought of as "a unit of work", where its main usage tends to revolve around build processes.  It has a string id from which the cli can call it by, a list of PromiseTask dependencies if any, a globalArgs object intended to store command line arguments, and a task function which actually does the work and may return either a value or a promise.

###Public properties
#### - id
```
id() -> string
id(string) -> this
```
**What it's for:**  
An id is necessary in order to match a PromiseTask with a commandline string.  This is also why it must be unique.

**Getter:** Returns a string  
**Setter:** Takes a string

**Details:**  
Takes a string which must be unique within the scope of a task directory.  For sake of simplicity, a string must match the following regex for it to be considered a valid task id:
```
/^[a-z_][a-z0-9_]*$/i
```
If it doesn't match then an error is thrown

**Example:**  
```
var task1 = new PromiseTask()
    .id('task1');
```

#### - dependencies
```
dependencies() -> Lazy.ArrayLikeSequence<PromiseTask>
dependencies(list of PromiseTask) -> this
```
**What it's for:**  
Dependencies allows a task to declare which tasks must finish prior to it running.  An added benefit of declaring dependencies is that ptr will check to make sure you don't have circular dependencies among your tasks.

**Getter Info:**  
Returns a Lazy.ArrayLikeSequence of PromiseTasks.  Typically the getter is for internal use.  

**Setter Info:**  
Takes one of the following  
1) A comma separated list of PromiseTasks  
2) An array of PromiseTasks  
3) A Lazy.ArrayLikeSequence of PromiseTasks (internally I use Lazy.js)

If anything else is given, an error is thrown.

**Details:**  
Dependencies are handled internally by calling bluebird's [Promise.all](https://github.com/petkaantonov/bluebird/blob/master/API.md#all---promise) function before the current task is ran.  For those unfamiliar, Promise.all runs the dependencies asynchronously.  If you need more complex logic (e.g. synchronous dependencies), please visit [this wiki section](https://github.com/olsonpm/promise-task-runner/wiki/General-Usage-Examples#complex-dependencies) which shows how to go about that.

**Example:**  
```
var task1 = new PromiseTask()
    .id('task1');

var task2 = new PromiseTask()
    .id('task2')
    .dependencies(task1); // or [task1]
```

#### - task
```
task() -> function
task(function) -> this
```
**What it's for:**  
Pretty self explanatory, it's the work to be done.

**Getter:** Returns the passed in task function  
**Setter:** Takes in a function with optionally one parameter.  That parameter is referred to in examples as the resultsArray and contains the positionally respective results corresponding to the task's dependencies.  The task function should either return nothing, a value, or a promise of a value.  If you pass anything other than a function into the task parameter, an error will be thrown.

**Details:**  
As one would expect, if the task function returns a promise then any PromiseTasks depending on it will only run once that promise is resolved.  Returned values get passed down into dependent tasks via the resultsArray.

**Examples:**  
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
        var msg = resultsArray[0];
        console.log("task2 ran, and task1 says: " + msg); 
    });

// prints
// task1 ran
// task2 ran, and task1 says: woocha
```

#### - globalArgs
```
globalArgs() -> object
globalArgs(object) -> this
```
**What it's for:**  
globalArgs is a generic name for an object intended to hold command line arguments made available to all tasks.  The reason I didn't call it 'commandLineArgs' is that the api is open for use programmatically, and not restricted to command line use.

**Getter Info:** Returns an object literal representative of any command line arguments passed in.  
**Setter Info:** Although this will tend to be for internal use, the setter takes in an object created via {} or Object and will throw an error otherwise.

**Details:**  
Although nothing's stopping you from setting globalArgs yourself, realize this is just a local property that happens to be set by the PromiseTaskManager upon running a task.  The ProjectTaskManager is handed command line arguments, which it then assigns to every task within its TaskContainer.  The point is you should not expect globalArgs to be an object for tasks to talk among each other.  I couldn't think of a clean way to implement that behavior, but am not ruling out coding it in the future as I understand it may be misleading.

**Example:**
```
var task1 = new PromiseTask()
    .id('task1')
    .task(function() { 
        var env = this.globalArgs().env;
        console.log("task1 ran with 'env' = '" + env + "'");
    });
```
###Prototyped methods
#### - run
```
run() -> Promise
```
**What it's for:**  
This runs the PromiseTask, and naturally its chain of dependencies.

**Details:**  
Returns a promise of the returned task value.  The only thing to keep in mind is that by calling this function manually, globalArgs won't be magically set.

**Example:**  
```
var task1 = new PromiseTask()
    .id('task1')
    .task(function() { 
        console.log('task1 ran');
    });

task1.run();
// prints 'task1 ran'
```

## TaskDependency (alias: PromiseTask)
**Summary:**  
TaskDependency exists to clarify intent of a task.  A PromiseTask represents a unit of work, but a TaskDependency represents a complex dependency for other tasks to declare.  Functionally speaking they are exactly the same (hence alias).  For a sensible example and further explanation, see [this wiki section](https://github.com/olsonpm/promise-task-runner/wiki/General-Usage-Examples#complex-dependencies).

## PromiseTaskContainer
**Summary:**  
A PromiseTaskContainer is just a wrapper for a collection of PromiseTasks.  It is used by the PromiseTaskManager to collect all the available tasks within a directory.  It is also used by each task file to export its list of tasks in an organized, succinct manner.  Typically you will only use this class to export your tasks for the command line to use, however the api is open in case you want to access it programmatically.

###Public constants
#### - CIRCULAR_ERROR_MESSAGE
**Description:** This is just a string which is used as the message when throwing an error for task circular dependencies.  It exists in case you want to handle circular dependency errors in a specific manner (as I did in ptr's cli library).  This is a simpler alternative to creating publicly available inherited Error types.  Please see [checkForCircularDependencies](#--checkforcirculardependencies) for more details.

###Prototyped methods
#### - addTask
```
addTask(PromiseTask) -> this
```
**What it's for:**  
Adds a task to this object's internal task list.

**Details:**  
This method only expects a single argument, which must be of type PromiseTask and also have a unique ID.  If either of those requirements aren't met, an error is thrown.

**Example:**
```
var ptc = new PromiseTaskContainer();
ptc.addTask(build);
```

#### - addTasks
```
addTask(list of PromiseTask) -> this
```
**What it's for:**  
Adds the tasks to this object's internal task list.

**Details:**  
addTasks takes one of the following 
1) A comma separated list of PromiseTasks  
2) An array of PromiseTasks  
3) A Lazy.ArrayLikeSequence of PromiseTasks (internally I use Lazy.js)

If anything else is given, an error is thrown.  An error will also be thrown if any of the id's in the list of tasks are not unique.

**Example:**
```
var ptc = new PromiseTaskContainer();
ptc.addTasks(clean, build);
// or addTasks([clean, build]) 
// or addTasks(Lazy([clean, build]))
```

#### - getTask
```
getTask(string, opt bool|false) -> PromiseTask
```
**What it's for:**  
Returns the task by string id.

**Details:**  
Takes a string and optionally a boolean indicating whether an error should be thrown if no id match is found.  The boolean defaults to false.

**Example:**
```
// assume ptc with task 'build'
var buildTask = ptc.getTask('build', true);
```

#### - gatherContainers
```
gatherContainers(list of PromiseTaskContainer) -> this
```
**What it's for:**  
Takes all the tasks found from each container and adds them to its internal list of tasks.  This is done in order to keep the tasks all in one place for ease of access and verifying uniqueness among all tasks.  This method is used by PromiseTaskManager, which gathers all the containers exported from a directory into its own container.

**Details:**  
Just like with dependencies and addTasks, this method takes one of the following  
1) A comma separated list of PromiseTaskContainer  
2) An array of PromiseTaskContainer  
3) A Lazy.ArrayLikeSequence of PromiseTaskContainers

Anything else will cause an error to be thrown.  An error will also be thrown if any of the containers have tasks with the same id.

**Example:**
```
// assume ./scripts.js and ./img.js are files which export PromiseTaskContainer's
var myTasks = new PromiseTaskContainer();
var allPromiseTasks = myTasks.gatherContainers(
        require('./scripts')
        , require('./img')
    );
```

#### - checkForCircularDependencies
```
checkForCircularDependencies() -> this
```
**What it's for:**  
I hate when I make a stupid mistake concerning node circular require dependencies, as the error message is far from clear.  I created this method since the same pitfall can occur with tasks.

**Details:**  
Throws an error with the message [CIRCULAR_ERROR_MESSAGE](#circular_error_message).  Attached to this error object is property 'originalMessage' with [toposort-class](https://github.com/gustavohenke/toposort)' original but less friendly detailed error message (includes cyclic nodes).  Returns 'this' if no circular dependencies exist.

**Example:**
```
// assume PromiseTaskContainer ptc which holds both tasks 'a' and 'b'.
//   Task a depends on task b, and vice versa
ptc.checkForCircularDependencies(); // throws error

// "Error: There exists a circular dependency in your tasks.  This is not allowed and must be fixed before running any tasks."
// "Original error message: Cyclic dependency found.  'a' is dependent of itself."
// "Dependency Chain: a -> b => a"
```

##PromiseTaskManager
**Summary:**  
PromiseTaskManager encapsulates the simple management of gathering all the tasks in a given directory, as well as passing through the globalArgs to all tasks prior to running a task.  I felt these methods were separate from the responsibilities of the container.

###Public properties

#### - taskContainer
```
taskContainer() -> PromiseTaskContainer
taskContainer(PromiseTaskContainer) -> this
```
**What it's for:**  
You can think of PromiseTaskManager as a simple wrapper around PromiseTaskContainer, as there's not much to it.  Typically tasks are added to this collection via [gatherTasks](#--gathertasks), however I'm leaving it open in case people want to add to this collection programmatically.

**Getter:** Returns the PromiseTaskContainer
**Setter:** Sets the PromiseTaskContainer

**Example:**
```
var ptm = new PromiseTaskManager()
    .taskContainer(new PromiseTaskContainer());
```

###Prototyped methods

#### - gatherTasks
```
gatherTasks(string) -> this
```
**What it's for:**  
This method takes in a directory path where it can gather all the tasks in the directory. This is a convenience method as ptr is intended to be used with a directory of tasks.  In ptr, the command line library passes its configured directory to this method, making all the tasks available for calling.

**Details:**  
This method works by calling require on each of the javascript files in the passed directory.  An error will be thrown if the exported type isn't PromiseTaskContainer.  All the containers are then gathered into PromiseTaskManager's container, where task id uniqueness will be enforced etc.

**Example:**
```
var ptm = new PromiseTaskManager()
    .gatherTasks('./tasks');
```

#### - runTask
```
runTask(string, opt object|null) -> Promise
```
**What it's for:**  
This method takes in a string id and optional globalArgs object, applies the globalArgs to all tasks and finally runs the task.  You can think of it as another convenience method catering typical ptr use.

**Example:**  
```
// assume ptm is a PromiseTaskManager with task 'build'
var taskResult = ptm.runTask('build', { env: 'prod' });
```

##CLI
**Summary:**  
The cli is your gateway to running tasks.  There also exist some commands to configure which directory the tasks live in.

Most of the cli info can be easily referenced via
```
$ ptr --help

# Or per command
$ ptr run-task --help
```
However for continuity's sake, I feel it's also helpful to explain the cli here.

###Commands

####run-task
```
run-task [options] <taskName> [globalTaskArgs...]

options
-d, --task-dir [taskDir]
-q, --quiet
```
**What it's for:**
This is probably the only command you'll use.  It runs any task found in taskDir.  Only tasks which have been added to a PromiseTaskContainer and exported may be called via the command line.  To see how that's done, see the example below.

**Non-option arguments:**  
taskName  
 \- The id of the task to run  
globalTaskArgs  
 \- Variadic, space-delimited argument in the format name=val.  Examples available below.

**Options:**  
task-dir  
 \- Manually overrides any configured taskDir value.
quiet  
 \- Won't display a success message

**Details:**  
Most the above should be self-explanatory, so I'll explain the taskDir configuration logic as it's not obvious.  There are 3 locations where taskDir can be configured - in ascending priority: cli (Default), environment variable, package.json.  The cli allows you to modify its default, and expects you to modify either the package.json or environment variable if you choose to do so.  The environment variable should be named 'PROMISETASKRUNNER_taskDir'.  The package.json object should look like the following:
```
"PromiseTaskRunner": {
    "taskDir": "<your directory path here>"
},
```

This should give you all the flexibility you need to manage multiple projects with different folder structures.

**Examples:**
```
// ./tasks/tasklib.js
var a = new PromiseTask()
    .id('a')
    .task(function() {
        // logic to display global args
    });

module.exports = (new PromiseTaskContainer()).addTask(a);
```
```
// ./my-tasks/tasklib.js
var b = new PromiseTask()
    .id('b')
    .task(function() {
        // just a regular old task
    });

module.exports = (new PromiseTaskContainer()).addTask(b);
```
```
$ ptr run-task a
Finished running task 'a' in 0.194 seconds

$ ptr -q run-task a

$ ptr -d "./my-tasks" run-task b
Finished running task 'a' in 0.194 seconds

$ ptr -q run-task a "arg1=pirate"
Task 'a' was passed 'arg1' with value 'pirate'

$ ptr -q run-task a "arg1=pirate" "nice_day=true"
Task 'a' was passed 'arg1' with value 'pirate'
Task 'a' was passed 'nice_day' with value 'true'
```

#### set-default-dir
```
set-default-dir [options] <taskDir>

options
-q, --quiet
```
**What it's for:**  
This allows you to set the default ptr configuration for taskDir - which is the directory searched through when finding a task.

**Non-option arguments:**  
taskDir  
 \- The new default configured directory

**Options:**  
quiet  
 \- suppresses success message

**Details:**  
By default, taskDir is set to './tasks' which is hardcoded.  Once you set it though, the value gets written to a config.json file located in the installed ptr directory.

**Example:**
```
$ ptr set-default-dir "./build-tasks"
Default directory is now './build-tasks'
```

#### get-default-dir
```
get-default-dir
```
**What it's for:**  
Displays the current default directory

**Example:**
```
$ ptr get-default-dir
Default task directory: ./build-tasks
```

#### get-active-dir
```
get-active-dir
```
**What it's for:**  
Due to a configurable taskDir, along with some configurations taking priority over others, it is necessary to know exactly what ptr will search when running "ptr run-task aTask".  This command will display the value and the location from where it's configured.

**Details:**  
In effort to keep information in one spot, please see [run-task](#run-task) for configuration details.

**Example:**
```
$ ptr get-active-dir
Task directory: './build-tasks' configured in 'package.json'
```