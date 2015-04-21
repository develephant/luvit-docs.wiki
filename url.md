**_Load the URL library:_**

**`local url = require('url')`**

## .parse(url [, parseQueryString])

> Parse the URL path into a table with its different parts as keys.

``` lua
local url_str = 'http://www.google.com/search?color=blue'
local parts_tbl = url.parse( url_str, true )
p( parts_tbl )
```

By passing `true` to the optional `parseQueryString` argument, the query string will be converted into a table of parts, making it simple to access parts of the query string.

---

#### URL Parts

Key | Description
-----: | -----------
`href` | The full path: `http://www.google.com:443/search?color=blue`
`protocol` | HTTP, HTTPS, etc: `http`
`host` | The host address: `www.google.com`
`hostname` | The hostname: `www.google.com` 
`port` | The port number: `443`
`path` | The path: `/search?color=blue`
`pathname` | The pathname: `/search`
`search` | The search query: `?color=blue`
`query` | The query string: `color=blue` or `{color="blue}` if parsed.