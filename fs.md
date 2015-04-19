**_Load the FS (filesystem) module._**

`local fs = require('fs')`

## .stringify(value, state)

> Serialize a Lua table into a JSON string.

``` lua
local tbl = { username = "Groucho" }
local json_str = json.stringify( tbl )
```

---
