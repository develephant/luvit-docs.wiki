:bulb: **See also: [Http Library](Http)**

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

:construction: 