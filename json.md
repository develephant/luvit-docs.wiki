**_Load the JSON library:_**

**`local json = require('json')`**

## .stringify(value [, state])

> Serialize a Lua table into a JSON string.

``` lua
local tbl = { username = "Groucho" }
local json_str = json.stringify( tbl )
```

---

## .parse(str [, pos][, nullval][, ...])

> Deserialize a JSON string into a Lua table.

``` lua
local json_str = '{ "username": "Groucho" }'
local tbl = json.parse( json_str )
```

---

## .null

> A null property type for JSON encoding.

``` lua
local tbl = { user = "Jane", is_working = json.null }
local json_str = json.stringify( tbl )
```