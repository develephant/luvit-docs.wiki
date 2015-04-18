**_Load the Net module._**

`local net = require('net')`

# TCP Client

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

## :destroy(exception, callback)

> Eradicate the socket instance.

``` lua
sock:destroy(nil, p('destruction!'))
```

---

## :listen(queueSize)

> Start listening on the socket instance.

``` lua
sock:listen(128)
```

---

## :getsockname()

> Get the socket instance info.

``` lua
sock:shutdown(p('shut down done!'))
```

---

# TCP Server

## :new(options)

> Create a new TCP socket server instance.

``` lua
local server = net.Server:new(options, connectionListener)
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
