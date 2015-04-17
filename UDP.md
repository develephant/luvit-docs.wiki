**_Working with the UDP Class._**

`local udp = require('dgram')`

## .createSocket(type, callback)

> Create a new UDP socket.

``` lua
local sock = udp.createSocket('fast', function() 
  --do work
end)
```
