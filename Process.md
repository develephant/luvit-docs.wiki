**_Process allows access to the running process meta._**

`local process = require('process')`

## process</a>

> The running process meta.

``` lua
--> Get process ID
local pid = process.pid

--> Get a reference to stdout
local stdout = process.stdout

--> Kill the running process
process.kill(pid)
```

####Process Properties and Methods

Prop/Method | Description
----- | -----------
**.argv** | get `args`
**.env** | The current environment
**.pid** | Get the running process PID
**.stdin** | Reference to `stdin`
**.stdout** | Reference to `stdout`
**.stderr** | Reference to `stderr`
**.on** | Process `on` listener
**.removeListener(name)** | Remove Process listener
**.exitCode** | get or set exit code
**.exit(code)** | Exit the main process with status code
**.kill(pid, signal)** | Kill the process by PID
**.nextTick(...)** | ??

