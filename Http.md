**_Load the HTTP module._**

`local http = require('http')`

# Client Request

## :write(data, encoding, callback)

> Write data to the client request.

``` lua
local req:write(data, encoding, callback)
```

---

## :done(data, encoding, callback)

> Send request data to the client and flush.

``` lua
local req:done(data, encoding, callback)
```

---

# Server Response

## :setHeader(name, value)

> Add to the response headers. Can be used multiple times.

``` lua
res:setHeader('host','192.168.0.1')
```

---