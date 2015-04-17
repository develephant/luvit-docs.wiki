**_Load the Net module._**

`local net = require('net')`

### TCP Client

## :new(options)

> Create a new TCP socket object instance.

``` lua
local sock = net.Socket:new()
```

---

## :connect(options_tbl, callback)

> Connect the socket instance to the peer. ??

``` lua
local options = {
  host="192.168.0.1",
  port = 23
}
sock:connect(options, p('connected!')
```

---

## :bind(ip, port)

> Bind the socket instance to an IP and/or port.

``` lua
sock:bind('192.168.0.1', 333)
```

---

## :address()

> Get the peer address of the socket instance.

``` lua
local addr = sock:address()
```

---

## :setTimeout(msecs, callback)

> Set the socket instance timeout value and callback.

``` lua
sock:setTimeout(10000, p('timed out'))
```

---

## :pause()

> Pause the message transmission for the socket instance. ??

``` lua
sock:pause()
```

---

## :shutdown(callback)

> Clean up the socket instance.

``` lua
sock:shutdown(p('shut down done!'))
```

---

## :nodelay(enable)

> Set the `nodelay` flag.  Boolean. ??

``` lua
sock:nodelay(true)
```

---

## :keepalive(enable, delay)

> Set `keepalive` flag the socket instance.  Delay ??

``` lua
sock:keepalive(true,10000)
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
