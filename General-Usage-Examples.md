# General Usage Examples
The intent of this page is to cover usage scenarios that ptr was built to handle.  This page will contain small, isolated, contrived examples in order to explain specific functionality.  The examples are ordered in ascending complexity, introducing one feature at a time.

##Example List
1. [Creating a task](https://github.com/olsonpm/promise-task-runner/wiki/Getting-Started#so-lets-create-a-task) (on the Getting Started page)
2. [Task with dependencies](#Task-with-dependencies)
3. [Task that reads a command-line argument](#Task that reads a command-line argument)
4. [Task that reads a result from depended task](#Task that reads a result from depended task)
5. [Complex dependencies](#Complex dependencies)

## Task with dependencies
The below example can be cloned
```
git clone https://github.com/olsonpm/promise-task-runner-ex2.git
```
This example builds off the code in [example 1](https://github.com/olsonpm/promise-task-runner/wiki/Getting-Started#so-lets-create-a-task).

**Summary:** In this example, we're going to create a task which cleans the dev directory, and have task 'copyHtml' depend on it.

**1)** To make our lives easier, let's import a few more packages
```
...
    , gulp = require('gulp')
    , bPromise = require('bluebird')
    , bFs = require('fs-bluebird')
    , bRimraf = bPromise.promisify(require('rimraf'));
```
**2)** Now before our copyHtml task, create a task named 'clean'.  Unfortunately I'm not aware of a package that recursively removes the contents of a directory, so below I just remove the directory and add it back afterward.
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
**3)** Let's modify the copyHtml task to make it dependent on clean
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

**4)** Now let's add the task to the container
```
ptc.addTasks(clean, copyHtml);
```
**5)** We are now all set to run the task!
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
This example can be cloned
```
git clone https://github.com/olsonpm/promise-task-runner-ex3.git
```
This example adds to the code created in [example 2](#task-with-dependencies).

**Summary:** We're going to modify cleanDev to clean whatever directory we tell it to.  We're also going to modify copyHtml to copy the html into that same directory.

**1)** Let's change the clean task to clean the directory that we tell it to, as opposed to the hard-coded 'dev' directory.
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

**2)** Now change the copyHtml task as well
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
**3)** Let's call the task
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

  runs a task defined in ./tasks

  Options:

    -h, --help                output usage information
    -d, --task-dir [taskDir]  task directory
    -q, --quiet               don't display success message
```
So following &lt;taskName&gt; is a variadic argument globalTaskArgs.  Ptr parses each argument via String.split using '=' as a delimiter.  Currently there is no escape functionality for arguments that contain the equals symbol.  Please raise an issue if that's functionality you need, or even better send a PR.

## Task that reads a result from depended task
This example can be cloned
```
git clone https://github.com/olsonpm/promise-task-runner-ex4.git
```
This example builds off the code in [example 3](#Task that reads a command-line argument).

**Summary:** We're going to create a couple test functions, then create a task which calls a test and passes its result down to any depended task.

**1)** Go ahead and delete tasks 'clean' and 'copyHtml' as we won't need them.  
**2)** To start, let's create a couple contrived tests and place them before your tasks
```
var myTests = {
    test1: t1
    , test2: t2
};

function t1() {
    return 'passed';
}

function t2() {
    return 'failed';
}
```
**3)** Create a task 'test'
```
var test = new PromiseTask()
    .id('test')
    .task(function() {
        var testToRun = this.globalArgs().testToRun;
        return myTests[testToRun]();
    });
```
'test' checks for a command line argument "testToRun" and runs that test, passing the result down.

**4)** And another task 'deploy' then make sure they're added to the PromiseTaskContainer
```
var deploy = new PromiseTask()
    .id('deploy')
    .dependencies(test)
    .task(function(resultsArray) {
        var env = this.globalArgs().env;
        if (env === 'prod' && resultsArray[0] === 'failed') {
            console.log('Test failed, not deploying to ' + env);
        } else {
            console.log('Deployed to ' + env);
        }
    });

ptc.addTasks(test, deploy);
```
'deploy' checks for a command line argument 'env'.  If it's equal to prod and the test failed, then we shouldn't deploy to the prod environment.

You'll see we access the results via a resultsArray which contain results positionally respective to the dependencies declaration.  The following explains by example:
```
var task1 = new PromiseTask()
	.id('task1')
	.dependencies(dependedTask1, dependedTask2)
	.task(function(resultsArray) {
		console.log(resultsArray[0]); // prints the results of dependedTask1
		console.log(resultsArray[1]); // prints the results of dependedTask2
	});
```
**5)** Time to call the tasks
```
$ ptr run-task test "testToRun=test1"
Finished running task 'test' in 0.192 seconds

$ ptr run-task deploy "testToRun=test1" "env=prod"
Deployed to prod
Finished running task 'deploy' in 0.194 seconds

$ ptr run-task deploy "testToRun=test2" "env=prod"
Test failed, not deploying to prod
Finished running task 'deploy' in 0.193 seconds
```

woot woot

## Complex dependencies
This example can be cloned
```
git clone https://github.com/olsonpm/promise-task-runner-ex4.git
```
This example builds off the code in [example 2](#Task-with-dependencies).

**Preface:** The only way ptr handles declared dependency logic is via bluebird's "Promise.all" function.  This means a task will only ever be called once all its dependencies are finished.  But what if you want tasks to execute synchronously or in another specific order?  After much thought, I decided the cleanest solution would be to handle complex dependency logic in a separate task.  This example explains how to go about that.

**Summary:** In this example, we're going to build a preDeploy task which first depends on a directory being built, then it being tested.  The reason for this is we may want to build an environment without testing, and we may want to test an environment without building.  But we always want to build _then_ test before deploying.

**1)** Again, delete the existing 'clean' and 'copyHtml' tasks  
**2)** Now build two tasks, one to build the code for a specific environment, then one to test an environment's code.
```
var build = new PromiseTask()
    .id('build')
    .task(function() {
        var env = this.globalArgs().env;
        console.log('built ' + env);
    });
var test = new PromiseTask()
    .id('test')
    .task(function() {
        var env = this.globalArgs().env;
        console.log('tested ' + env);
    });
```
**3)** Here's the new part.  The following just creates another task, but it's aliased as 'TaskDependency' for sake of clarifying intent.
```
var preDeploy = new TaskDependency()
    .id('preDeploy')
    .task(function() {
        return build.run()
            .then(function() {
                return test.run()
            });
    });
```
The above just uses promise language to say "first build, then test and return the result of test"

A few things are important to note here.
 - Essentially you are declaring a dependency within a task by doing this.  Ptr comes with a feature that detects circular dependencies before running any tasks.  It is only capable of checking declared dependencies though, not those built within task functions - so be aware that you now have the power to shoot your own foot.
 - It was difficult for me to think of an example that was simple enough to introduce the feature yet didn't result in a reader scratching their head saying, "but why?".  I know this is a new feature introduced in Gulp 4 because there are legitimate uses, but those tend to be more complex edge cases and thus you may never need it.

Moving on!

**4)** Create the 'deploy' task and add the three PromiseTasks to your container
```
var deploy = new PromiseTask()
    .id('deploy')
    .dependencies(preDeploy)
    .task(function() {
        var env = this.globalArgs().env;
        console.log('deployed ' + env);
    });

ptc.addTasks(build, test, deploy);
```
Notice preDeploy listed as a dependency - after all it really just is a task.

Another important note
 - There's nothing to stop you from foregoing the 'preDeploy' task and writing 'deploy' like the following:
```
var deploy = new PromiseTask()
    .id('deploy')
    .task(function() {
        return build.run()
            .then(function() {
                return test.run()
            })
            .then(function() {					
                var env = this.globalArgs().env;
                console.log('deployed ' + env);
            });
    });
```
You will get the same result, but I believe this is harder to read than explicitly stating your task dependencies.  I understand this is the javascript world and everything will be abused, but think twice before you embed dependencies within your tasks because your future self might hate you for it!

**5)** Run the tasks
```
$ ptr run-task --quiet build "env=prod"
built prod

$ ptr run-task --quiet test "env=prod"
tested prod

$ ptr run-task --quiet deploy "env=prod"
built prod
tested prod
deployed prod
```

I think that covers all the examples I felt were necessary to write.  If you think others would be helpful, just let me know.