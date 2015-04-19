**_Load the FS (filesystem) module._**

`local fs = require('fs')`

## .close(fd, callback)

> Close a file asynchronously.

``` lua
fs.close(fd, function() p('closed') end)
```

---

## .closeSync(fd)

> Close a file.

``` lua
fs.close(fd)
```

---

## .open(path, flags, mode, callback)

> Open a file asynchronously.

``` lua
local file = fs.open(path, flags, mode, function() p('closed') end)
```

---

## .openSync(fd)

> Open a file.

``` lua
local file = fs.openSync(path, flags, mode)
```

---