**_Load the Querystring library._**

**`local querystring = require('querystring')`**

## .parse(str, sep, eq)

> Parse the querystring into a table. URL decoded tokens.

``` lua
local qs_tbl = querystring.parse( str )
```

---

## .urlencode(str)

> URL encode a string value.

``` lua
local urlencoded = querystring.urlencode( str )
```

---

## .urldecode(str)

> URL decode a string value.

``` lua
local urldecoded = querystring.urldecode( str )
```