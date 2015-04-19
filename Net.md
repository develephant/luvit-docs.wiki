**_Load the Net module._**

`local net = require('net')`

# TCP Client (Socket)

## :new()

> Create a new TCP client instance.

``` lua
local client = net.Socket:new()
```

---

## :connect(options_tbl, callback)

> Connect the client instance to the peer. ??

``` lua
local options = {
  host="192.168.0.1",
  port = 23
}
client:connect(options, p('connected!')
```

---

## :bind(ip, port)

> Bind the client instance to an IP and/or port.

``` lua
client:bind('192.168.0.1', 333)
```

---

## :address()

> Get the peer address of the client instance.

``` lua
local addr = client:address()
```

---

## :setTimeout(msecs, callback)

> Set the client instance timeout value and callback.

``` lua
client:setTimeout(10000, p('timed out'))
```

---

## :pause()

> Pause the message transmission for the client instance. ??

``` lua
client:pause()
```

---

## :shutdown(callback)

> Clean up the client instance.

``` lua
client:shutdown(p('shut down done!'))
```

---

## :nodelay(enable)

> Set the `nodelay` flag for client instance.  Boolean. ??

``` lua
client:nodelay(true)
```

---

## :keepalive(enable, delay)

> Set `keepalive` flag the client instance.  Delay ??

``` lua
client:keepalive(true,10000)
```

---

## :destroy(exception, callback)

> Eradicate the client instance.

``` lua
client:destroy(nil, p('bye client'))
```

---

## :listen(queueSize)

> Start listening on the client instance.

``` lua
client:listen(128)
```

---

## :getsockname()

> Get the socket client info.

``` lua
local sockname = client:getsockname()
```

---

### Events

Event | Description
-----: | ----------
**connection** | A new connection.
**data** | Incoming `data` from the client.
**close** | The client instance has closed.
**timeout** | The client instance has timed out.
**error** | The client instance has thrown as error.

# TCP Server

## .createServer(options, connectionListener)

> Create a new TCP socket server instance.

``` lua
local server = net.Server.createServer(options, connectionListener)
```

---

## :address()

> Get the address of the socket server instance.

``` lua
local addr = server:address()
```
---

## :close(callback)

> Close the socket server instance.

``` lua
server:close(p('server closed!'))
```

---

## :destroy(err, callback)

> Eradicate the socket server instance.

``` lua
server:destroy(nil, p('destruction!'))
```

---

## :listen(port, ip, callback)

> Start listening on the socket server instance.

``` lua
server:listen(80, '192.168.0.1', p('listening'))
```

---

### Events

Event | Description
-----: | ----------
**connection** | A new connection is being requested.
**close** | The server haas closed.
**error** | The server has thrown as error.
