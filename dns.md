**_Load the DNS library:_**

**`local dns = require('dns')`**

## .setServers(servers)

> Set the DNS lookup servers.

``` lua
local servers = {
  { host = '8.8.8.8', port = 53, tcp = false },
  { host = '8.8.4.4' port = 53, tcp = false }
}
dns.setServers( servers )
```

---

## .setTimeout(timeout)

> Set the lookup timeout.

``` lua
dns.setTimeout(10000)
```

---

## .setDefaultServers()

> Set/reset servers to the default lookup servers (Goggle DNS).

``` lua
dns.setDefaultServers()
```

---

## .setDefaultTimeout()

> Set/reset timeout to the default setting (2 secs).

``` lua
dns.setDefaultTimeout()
```

---

## .loadResolver(options)

> Load the resolver from source.

``` lua
local servers = dns.loadResolver( { file = '/etc/resolv.conf' } )
```

---

## .resolve*(name, callback)

> Various resolve type methods.  Callback required.

``` lua
dns.resolveMx('www.google.com', function( err, answers )
  if not err then
    p( answers )
  end
end)
```

Method | Description
-----: | -----------
**.resolve4(name, callback)** | Resolve IP4
**.resolve6(name, callback)** | Resolve IP6
**.resolveSrv(name, callback)** | Resolve SR
**.resolveMx(name, callback)** | Resolve MX
**.resolveNs(name, callback)** | Resolve NS
**.resolveCname(name, callback)** | Resolve CNAME
**.resolveTxt(name, callback)** | Resolve TXT
