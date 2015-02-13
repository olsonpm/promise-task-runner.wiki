## Install
```
# For command-line usage
$ npm install -g promise-task-runner

# For local project
$ npm install --save-dev promise-task-runner
```

## A brief on how promise-task-runner is structured
Ptr by default assumes a directory ./tasks which contains require'able javascript files.  It also assumes each file exports a [PromiseTaskContainer](https://github.com/olsonpm/promise-task-runner/wiki/API#promisetaskcontainer) e.g.
```
var ptc = new require('promise-task-runner').PromiseTaskContainer();
module.exports = ptc;
```
You will receive an error if the above assumptions are not met.  

Of course the directory name 'tasks' is configurable:
```
$ ptr set-default-dir "./build-tasks"
Default directory is now './build-tasks'

$ # Or specify via command line
$ ptr run-task -d "./my-tasks" scripts
```

It is also configurable via an environment variable or a package.json property.  More details on configuration and the [cli in general can be found in the api](https://github.com/olsonpm/promise-task-runner/wiki/API#cli).

## So let's create a task
This example can be cloned
```
git clone https://github.com/olsonpm/promise-task-runner-ex1.git
```
Assume the following project directory structure:
```
Project/
  /src
    /index.html
  /dev
```
In this example, we're going to create a task which copies all *.html files from src into dev.

1) Create a folder 'tasks' in your root project directory  
2) In 'tasks', create html.js  
3) Start by adding the following setup code to html.js  
```
var ptr = require('promise-task-runner')
    , PromiseTask = ptr.PromiseTask
    , PromiseTaskContainer = ptr.PromiseTaskContainer
    , gulp = require('gulp');

var ptc = new PromiseTaskContainer();
```
4) Now write a task to copy all html files from src to dev
```
var copyHtml = new PromiseTask()
    .id('copyHtml')
    .task(function() {
        gulp.src('src/**/*.html')
            .pipe(gulp.dest('dev'));
    });
```
5) Add the task to our promise task container
```
ptc.addTasks(copyHtml);
```
6) And export the container
```
module.exports = ptc;
```
7) Now via commandline, with your cwd matching the project root, run
```
$ ptr run-task copyHtml
Finished running task 'copyHtml' in 0.192 seconds
```
You have just conceived dev/index.html.

###Quick note
The cli is built using [commander](https://github.com/tj/commander.js), so feel free to browse their library for any questions related to command-line usage.  For the most part "ptr -h" and "ptr &lt;command&gt; -h" should give you everything you need to know.