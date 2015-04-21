**_Load the Path library:_**

**`local path = require('path')`**

:scream_cat: _Missing `path.net` and `path.posix`_  

## :new(root, sep)

> Create a new Path instance.

``` lua
local my_path = path:new()
```

---

## :getRoot(filepath)

> Get root of the filepath from the path instance.

``` lua
local path_root = path:getRoot(filename)
```

---

## :getSep()

> Get the current separator from the path instance.

``` lua
local sep = path:getSep()
```

---

## :pathsEqual(fp_a, fp_b)

> Check if two paths are equal.

``` lua
local is_equal = path:pathsEqual(path_1, path_2)
```

---

## :normalize(filepath)

> Normalize the filepath from the path instance.

``` lua
local normalized = path:normalize(filepath)
```

---

## :join(...)

> Join the path from the path instance.

``` lua
local joined = path:join(...)
```

---

## :resolve(...)

> Resolve path from the path instance.

``` lua
local resolved = path:resolve(...)
```

---

## :relative(from, to)

> Returns the relative path from 'from' to 'to'.

``` lua
local rel_path = path:relative(path_from, path_to)
```

---

## :dirname(filepath)

> Returns the directory name from the filepath.

``` lua
local dir_name = path:dirname(filepath)
```

---

## :basename(filepath, expected_ext)

> Returns the basename from the filepath.

``` lua
local b_name = path:basename(filepath)
```

---

## :extname(filepath)

> Returns the extension from the filepath.

``` lua
local rel_path = path:relative(path_from, path_to)
```

---
