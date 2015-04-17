**_Working with the UDP Class._**

`local udp = require('dgram')`

## .createSocket(type, callback)

> Create a new UDP socket.

``` lua
local sock = udp.createSocket(nil, function() 
  --do work
end)
```

---

#### UDP Socket Instance Methods

Method | Description
----- | -----------
**:send(data, port, host, callback)** | Sends a packet
**:bind(port, host, options)** | Bind the the port
**:close(callback)** | Close the socket instance
**:address()** | Get the socket address
**:setBroadcast(status)** | Set the broadcast status
**:setTTL(ttl)** | Set the TTL of the socket
**:setTimeout(msecs, callback)** | Set the connection timeout

