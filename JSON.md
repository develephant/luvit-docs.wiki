**_Load the JSON module._**

`local json = require('json')`

## .encode(value, state)

> Serialize a Lua table into a JSON string.

``` lua
local tbl = { username = "Groucho" }
local json_str = json.encode( tbl )
```

---

## .decode(str, pos, nullval, ...)

> Deserialize a JSON string into a Lua table.

``` lua
local json_str = '{ "username": "Groucho" }'
local tbl = json.decode( json_str )
```