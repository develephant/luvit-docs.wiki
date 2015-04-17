**_Working with the DNS Class._**

`local dns = require('dns')`

## .setServers(servers)

> Set the DNS servers. ??

``` lua
dns.setServers('8.8.8.8','4.4.4.4')
```

---

## .setTimeout(timeout)

> Set the lookup timeout. ??

``` lua
dns.setTimeout(60000)
```

---

## .setDefaultServers()

> Set/reset the default lookup servers. ??

``` lua
dns.setDefaultServers()
```

---

## .setDefaultTimeout()

> Set/reset timeout to the defualt. ??

``` lua
dns.setDefaultTimeout()
```

---

## .loadResolver(options)

> Load the resolvers. ??

``` lua
local servers = dns.loadResolver(options)
```

---

#### UDP Socket Instance Methods

Method | Description
----- | -----------
**:send(data, port, host, callback)** | Sends a packet
**:bind(port, host, options)** | Bind the the port
**:close(callback)** | Close the socket instance
**:address()** | Get the socket address
**:setBroadcast(status)** | Set the broadcast status
**:setTTL(ttl)** | Set the TTL of the socket
**:setTimeout(msecs, callback)** | Set the connection timeout
