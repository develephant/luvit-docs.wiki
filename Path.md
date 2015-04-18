**_Load the Path module._**

`local path = require('path')`

## :new(root, sep)

> Create a new Path instance.

``` lua
local my_path = path:new()
```

---

## :getRoot(filepath)

> Get root of the filepath from the path instance.

``` lua
local path_root = path:getRoot(filename)
```

---

#### UDP Socket Instance Methods

Method | Description
-----: | -----------
**:send(data, port, host, callback)** | Sends a packet
**:bind(port, host, options)** | Bind the the port
**:close(callback)** | Close the socket instance
**:address()** | Get the socket address
**:setBroadcast(status)** | Set the broadcast status
**:setTTL(ttl)** | Set the TTL of the socket
**:setTimeout(msecs, callback)** | Set the connection timeout
