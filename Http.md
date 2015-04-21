**_Load the HTTP library:_**

**`local http = require('http')`**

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

###Properties

Key | Description
---: | ----------
**url** | The full url for the request.
**method** | The method used `GET` or `POST`.
**headers** | A table of headers by key / value.

You can retrieve headers like so:

`local user_agent = request.headers["user-agent"]`

Loop over all header keys and print results:

``` lua
for name, value in pairs( request.headers ) do
  p( name, value )
end
```

Get the method type used for the request:

``` lua
local method = request.method
if method == 'GET' then
  p('Do GET stuff')
elseif method == 'POST' then
  p('Do POST stuff')
end
```

### Events

Event | Description
-----: | ----------
**data** | A new chunk of data has arrived (POST).
**end** | All data has been received (POST).
**close** | The socket was closed.

To process a `POST` request body, study the following:

``` lua
local post_body = ''
local buffer = ''

if request.method == 'POST' then
  --Start data gathering with data event
  req:on('data', function(chunk)
    --Add to the buffer
    buffer = buffer .. chunk
  end)
  --We have all the data
  req:on('end', function()
    --Move and reset buffer content
    post_body = buffer
    p( post_body )
    --Reset the buffer
    buffer = ''
  end)
end
```

# Response Object

###Properties

Key | Description
---: | ----------
**statusCode** | The response status code (default=200).
**headers** | Any response headers you want to send.
**headersSent** | Have the headers been sent?
**encode(opts_tbl)** | ?? method?

###Methods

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

## :write(chunk)

> Add some data to the response.

``` lua
res:write(chunk)
```

---

## :finish(final_chunk)

> Send the full response to the client, with an optional final chuck.

``` lua
res:finish(final_chunk)
```

---

###Example
``` lua
local http = require('http')

server = http.createServer(function(request, response)

  local req = request --The client request object
  local res = response --The server response object

  -->Set a response header
  res:setHeader("X-Auth-App", "1ad12ef23a3")
  -->Write a chunk to the buffer
  res:write("Welcome to the server")
  -->Flush output to the client
  res:finish()

end):listen(8080, '192.168.0.1', function() p('listening') end)
```