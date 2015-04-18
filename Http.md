**_Load the HTTP module._**

`local http = require('http')`

## .createServer(handler)

> Set up an HTTP server instance.

``` lua
local server = http.createServer(function(request,response)
  p( request )
  p( response )
end)
```

---

## :listen(port, host, callback)

> Start listening for connections.

``` lua
server:listen(8080, '192.168.0.1', p('Server listening...'))
```

**Or combine the `createServer` and `listen` in one call:**

``` lua
server = http.createServer(function(request, response)
  p( request )
  p( response )
end):listen(8080, '192.168.0.1', p('Server listening...'))
```

---

## :close()

> Close the HTTP server instance.

``` lua
server:close()
```

---

# Request Object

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

# Response Object

## .createServer(onRequest)

> Start up an HTTP server and start servicing requests.

``` lua
local server = http.createServer(function(request,response)
  p( request )
  p( response )
end)
```

---

## :setHeader(name, value)

> Add to the response headers. Can be used multiple times.

``` lua
res:setHeader('host','192.168.0.1')
```

---

## :getHeader(name)

> Get a response header value.

``` lua
local value = res:getHeader('host')
```

---

## :removeHeader(name)

> Remove a response header from the headers.

``` lua
res:removeHeader(name)
```

---

## :finish(chunk)

> Send the full response to the client.

``` lua
res:finish(chunk)
```

---