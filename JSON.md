**_Load the JSON module._**

`local json = require('json')`

## .encode(value, state)

> Encode a Lua table to a JSON object.

``` lua
local tbl = { username = "Groucho" }
local json_encoded = json.encode( tbl )
```