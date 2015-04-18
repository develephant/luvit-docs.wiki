**_Load the HTTP module._**

`local http = require('http')`

## .parse(url, parseQueryString)

> Parse the URL path into a table with its different parts.

``` lua
local url_parts_tbl = url.parse( url_str )
p( url_parts_tbl.path )
```

---