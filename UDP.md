**_Load the UDP module._**

`local dgram = require('dgram')`

## .createSocket(type, callback)

> Create a new UDP socket instance.

``` lua
local sock = dgram.createSocket(nil, p('created!'))
```

---

## :send(data, port, host, callback)

> Send a message packet from the socket instance.

``` lua
sock:send('{"msg":"Hello"}', 80, '192.0.0.1', p('send!'))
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

