**_Load the JSON module._**

`local json = require('json')`

## .encode(value, state)

> Encode a Lua table to a JSON string.

``` lua
local tbl = { username = "Groucho" }
local json_encoded = json.encode( tbl )
```

---

## .decode(str, pos, nullval, ...)

> Decode a JSON string to a Lua table.

``` lua
local json_str = '{ "username": "Groucho" }'
local tbl = json.decode( json_str )
```