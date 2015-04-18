**_Load the Path module._**

`local path = require('path')`

## :new(root, sep)

> Create a new Path instance.

``` lua
local my_path = path:new()
```

---

## :getRoot(filepath)

> Get root of the filepath from the path instance.

``` lua
local path_root = path:getRoot(filename)
```

---

## :getSep()

> Get the current separator from the path instance.

``` lua
local sep = path:getSep()
```

---

## :pathsEqual(fp_a, fp_b)

> Check if two paths are equal.

``` lua
local is_equal = path:pathsEqual(path_1, path_2)
```

---

## :normalize(filepath)

> Normalize the filepath from the path instance.

``` lua
local normalized = path:normalize(filepath)
```

---

## :join(...)

> Join the path from the path instance.

``` lua
local joined = path:join(...)
```

---

## :resolve(...)

> Resolve path from the path instance.

``` lua
local resolved = path:resolve(...)
```

---

## :relative(from, to)

> Returns the relative path from 'from' to 'to'.

``` lua
local rel_path = path:relative(path_from, path_to)
```

---

## :dirname(filepath)

> Returns the directory name from the filepath.

``` lua
local dir_name = path:dirname(filepath)
```

---

## :basename(filepath, expected_ext)

> Returns the basename from the filepath.

``` lua
local b_name = path:basename(filepath)
```

---

## :extname(filepath)

> Returns the extension from the filepath.

``` lua
local rel_path = path:relative(path_from, path_to)
```

---
#### UDP Socket Instance Methods

Method | Description
-----: | -----------
**:send(data, port, host, callback)** | Sends a packet
**:bind(port, host, options)** | Bind the the port
**:close(callback)** | Close the socket instance
**:address()** | Get the socket address
**:setBroadcast(status)** | Set the broadcast status
**:setTTL(ttl)** | Set the TTL of the socket
**:setTimeout(msecs, callback)** | Set the connection timeout
