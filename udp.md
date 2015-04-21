**_Load the UDP library:_**

**`local dgram = require('dgram')`**

## .createSocket(type, callback)

> Create a new UDP socket instance.

``` lua
local sock = dgram.createSocket(??, p('created!'))
```

---

## :send(data, port, host, callback)

> Send a message packet from the socket instance.

``` lua
sock:send('{"msg":"Hello"}', 80, '192.0.0.1', p('send!'))
```

---

## :bind(port, host, options)

> Bind the socket instance.

``` lua
sock:bind(80, '192.0.0.1', options)
```

---

## :close(callback)

> Close the socket instance.

``` lua
sock:close(p('closed!))
```

---

## :address()

> Get the address of the socket instance.

``` lua
local addr = sock:address()
```

---

## :setBroadcast(status)

> Broadcast status on the socket instance.

``` lua
sock:setBroadcast(status)
```

---

## :setTTL(ttl)

> Set the time to live (ttl) of the socket instance.

``` lua
sock:setTTL(5000)
```

---

## :setTimeout(msecs, callback)

> Set the timeout of the socket instance.

``` lua
sock:setTimeout(2000, p('timeout'))
```

---

### Events

Event | Description
-----: | ----------
**message** | Incoming message
**error** | Error has occurred.

