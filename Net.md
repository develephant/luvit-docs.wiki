**_Load the Net module._**

`local net = require('net')`

### Client

## :new(options)

> Create a new TCP socket object.

``` lua
local sock = net.Socket:new()
```

---

## :bind(ip, port)

> Bind the socket to an IP and/or port.

``` lua
sock:bind('192.168.0.1', 333)
```

---

## :bind(ip, port)

> Bind the socket to an IP and/or port.

``` lua
sock:bind('192.168.0.1', 333)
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
