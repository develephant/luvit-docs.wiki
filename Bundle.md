**_Load the Bundle module._**

`local bundle = require('luvi').bundle`

## .stat(path)

> Load metadata about a file in the bundle.

``` lua
local meta = bundle.stat(path)

p( meta.type )
p( meta.mtime )
p( meta.size )
```

Meta table will include the following keys:
`meta.type`
`meta.mtime`
`meta.size`
---

## .readdir(path)

> Read a directory. Returns a list of filenames in the directory.

``` lua
local dir_arr = bundle.readdir(path)
```

---

## .readfile(path)

> Read the contents of a file.

``` lua
local file_contents = bundle.readfile(path)
```

---