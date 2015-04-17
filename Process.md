**_Process allows access to the running process meta._**

## process</a>

> The running process meta. Global.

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
**.on** | Process `on` listener
**.removeListener(name)** | Remove Process listener
**.exitCode** | get or set exit code
**.exit(code)** | Exit the main process with status code
**.kill(pid, signal)** | Kill the process by PID
**.nextTick(...)** | ??

