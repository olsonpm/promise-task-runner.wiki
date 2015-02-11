# General Usage Examples
The intent of this page is to cover usage scenarios that ptr was built to handle.  This page will contain small, isolated, contrived examples in order to explain specific functionality.  The examples are ordered in ascending complexity, introducing features one at a time.

##Example List
1. [Creating a task](https://github.com/olsonpm/promise-task-runner/wiki/Getting-Started#so-lets-create-a-task)
2. [Task with dependencies](#Task-with-dependencies)
3. [Task that reads a command-line argument](#Task that reads a command-line argument)

## Task with dependencies
Note: The below example can be cloned
```
git clone https://github.com/olsonpm/promise-task-runner-ex2.git
```
This example builds off the code in [example 1](https://github.com/olsonpm/promise-task-runner/wiki/Getting-Started#so-lets-create-a-task).

In this example, we're going to create a task which cleans the dev directory, and have copyHtml depend on cleanDev

1) To make our lives easier, let's import a few more packages
```
...
    , gulp = require('gulp')
    , bPromise = require('bluebird')
    , bFs = require('fs-bluebird')
    , bRimraf = bPromise.promisify(require('rimraf'));
```
2) Now before our copyHtml task, create a task named 'clean'.  Unfortunately I'm not aware of a package that recursively removes the contents of a directory, so below I just remove the directory and add it back afterward.
```
var clean = new PromiseTask()
    .id('clean')
    .task(function() {
        return bRimraf('dev')
            .then(function() {
                console.log('dev cleaned');
                return bFs.mkdir('dev');
            });
    });
```
3) Let's modify the copyHtml task to make it dependent on clean
```
var copyHtml = new PromiseTask()
    .id('copyHtml')
    .dependencies(clean)
    .task(function() {
        gulp.src('src/**/*.html')
            .pipe(gulp.dest('dev'));
    });
```
Note: You could have set the dependency at any point before the tasks are added to the container and exported.  There's no importance with the ordering I use above.

4) Now let's add the task to the container
```
ptc.addTasks(clean, copyHtml);
```
5) We are now all set to run the task!
```
$ ptr run-task clean
dev cleaned
Finished running task 'clean' in 0.194 seconds

$ ptr run-task copyHtml
dev cleaned
Finished running task 'copyHtml' in 0.197 seconds
```
You will notice that running clean by itself results in an empty dev directory.  Neato?


## Task that reads a command-line argument
Note: The below example can be cloned
```
git clone https://github.com/olsonpm/promise-task-runner-ex3.git
```
This example adds to the code created in [example 2](#task-with-dependencies).

1) Let's change the clean task to clean the directory that we tell it to, as opposed to the hard-coded 'dev' directory.
```
var clean = new PromiseTask()
    .id('clean')
    .task(function() {
        var env = this.globalArgs().env;
        return bRimraf(env)
            .then(function() {
                console.log(env + ' cleaned');
                return bFs.mkdir(env);
            });
    });
```
Notice we grab the command line argument via this.globalArgs().  'this' points to the PromiseTask object and globalArgs is a public property set via the command line.  How that happens will be discussed shortly.

2) Now change the copyHtml task as well
```
var copyHtml = new PromiseTask()
    .id('copyHtml')
    .dependencies(clean)
    .task(function() {
        var env = this.globalArgs().env;
        console.log('html copied into ' + env);
        gulp.src('src/**/*.html')
            .pipe(gulp.dest(env));
    });
```
3) Let's call the task
```
$ ptr run-task copyHtml "env=test"
test cleaned
html copied into test
Finished running task 'copyHtml' in 0.194 seconds

$ ptr run-task copyHtml "env=prod"
prod cleaned
html copied into prod
Finished running task 'copyHtml' in 0.194 seconds
```
Note: to pass in multiple cli variables, you'd use the format:
```
$ ptr run-task taskname "argName1=argVal1" "argName2=argVal2"
```

To explain how the above works, it's easiest to show the following
```
$ ptr run-task -h

  Usage: run-task [options] <taskName> [globalTaskArgs...]

  runs a task defined in ./task-manager

  Options:

    -h, --help                output usage information
    -d, --task-dir [taskDir]  task directory
    -q, --quiet               don't display success message
```
So following &lt;taskName&gt; is a variadic argument globalTaskArgs.  Ptr parses each argument via String.split using '=' as a delimiter.  Currently there is no escape functionality for arguments that contain the equals symbol.  Please raise an issue if that's functionality you need, or even better send a PR.