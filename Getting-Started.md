## Install
```
# For command-line usage
$ npm install -g promise-task-runner

# For local project
$ npm install --save-dev promise-task-runner
```

## A brief on how promise-task-runner is structured
Ptr by default assumes a directory ./tasks which contain require'able javascript files.  It also assumes each file exports a PromiseTaskContainer in the format:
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

It is also configurable via an environment variable or a package.json property.  More details on configuration and the CLI in general can be found in the API.

## So Let's create a task
Assume the following project directory structure:
```
Project/
  /src
    /index.html
  /dev
```

1. Create a folder 'tasks' in your root project directory
2. In 'tasks', create html.js
3. Install . Copy the following code into html.js
```
var ptr = require('promise-task-runner')
    , PromiseTask = ptr.PromiseTask
    , PromiseTaskContainer = ptr.PromiseTaskContainer;

