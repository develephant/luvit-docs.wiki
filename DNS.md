**_Working with the DNS Class._**

`local dns = require('dns')`

## .setServers(servers)

> Set the DNS servers.

``` lua
local servers = {
  { host = '1.2.3.4', port = 53, tcp = false },
  { host = '192.168.0.1' port = 80, tcp = false }
}
dns.setServers( servers )
```

---

## .setTimeout(timeout)

> Set the lookup timeout. ??

``` lua
dns.setTimeout(60000)
```

---

## .setDefaultServers()

> Set/reset servers to the default lookup servers.

``` lua
dns.setDefaultServers()
```

---

## .setDefaultTimeout()

> Set/reset timeout to the default setting.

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

#### DNS Resolve Methods

Method | Description
----- | -----------
**.resolve4(name, callback)** | Resolve IP4 ??
**.resolve6(name, callback)** | Resolve IP6 ??
**.resolveSrv(name, callback)** | Resolve SR
**.resolveMx(name, callback)** | Resolve MX
**.resolveNs(name, callback)** | Resolve NS
**.resolveCname(name, callback)** | Resolve CNAME
**.resolveTxt(name, callback)** | Resolve TXT
