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