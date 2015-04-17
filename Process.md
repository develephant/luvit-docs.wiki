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
---

####Process Properties and Methods

Item | Description
----- | -----------
**:on(name, callback)** | Listens for an event
