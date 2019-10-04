you can use vscode to debug a node instance running with plugin inside a gmod server.

first thing you need to do is initialize the node environment with a debug port argument
```lua
initNode("C:\\path\\to\\the\\file.js", {
    debugPort = "9229"  
})
```

after this we need to setup vscode to connect to a gmod instance, this mean that you have to use the vscode debugger to start the gmod instance

step 1: configure .vscode/launch.json to look something like this
```json
    "configurations": [
        {
            "type": "node",
            "request": "launch",
            "name": "Launch Program",
            "runtimeExecutable": "npm",
            "runtimeArgs": ["run-script", "debug"],
            "port": 9229,
            "timeout": 50000
        }
    ]
```
step 2: create npm run script to run a javascript file
this can be done simply like this
```json
  "scripts": {
    "debug": "node .vscode/run.js"
  },
```

step 3: create the run.js file
mine looks like this
```js
var exec = require('child_process').exec;
exec("C:\\my_garrysmod_server\\srcds.exe -console -game garrysmod +map gm_construct +maxplayers 127 +gamemode sandbox -port 27026 -insecure", {
    cwd: "C:\\my_garrysmod_server"
})
```
you can use the arguments for the srcds.exe that you are comfortable with