:construction: Contributions welcome.

**_Load the Childprocess module._**

`local childprocess = require('childprocess')`

## .spawn(command, args, options )

> Create a new child process.

``` lua
local ch_process = childprocess.spawn(command, args, options )
```

#### Child Process Instance Methods

Method | Description
-----: | -----------
**:setHandle(handle)** | Set the spawned process handle. ??
**:setPid(pid)** | Set the spawned process pid. ??
**:kill(signal)** | Kill the spawned process. ??
**:close()** | Close the spawned process. ??
**:destroy()** | Destroy the spawned process. ??