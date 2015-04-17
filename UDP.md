**_Working with the UDP Class._**

`local udp = require('dgram')`

## .createSocket(type, callback)

> Create a new UDP socket.

``` lua
local sock = udp.createSocket(nil, function() 
  --do work
end)
```

---

#### UDP Socket Instance Methods

Method | Description
----- | -----------
**.argv** | get `args`

