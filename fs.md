**_Load the FS (filesystem) module._**

`local fs = require('fs')`

## .close(fd, callback)

> Close a file asynchronously.

``` lua
fs.close(fd, function() p('closed') end)
```

---

## .closeSync(fd)

> Close a file.

``` lua
fs.close(fd)
```

---

## .open(path, flags, mode, callback)

> Open a file asynchronously.

``` lua
local file = fs.open(path, flags, mode, p)
```

---

## .openSync(fd)

> Open a file.

``` lua
local file = fs.openSync(path, flags, mode)
```

---

## .read(fd, size, offset, callback)

> Read a file asynchronously.

``` lua
local file = fs.read(fd, size, offset, p)
```

---

## .readSync(fd, size, offset)

> Read a file.

``` lua
local file = fs.readSync(fs, size, offset)
```

---

## .unlink(path, callback)

> Delete a file asynchronously.

``` lua
fs.unlink(path, p)
```

---

## .unlinkSync(path)

> Delete a file.

``` lua
fs.unlinkSync(path)
```

---

## .write(fd, offset, data, callback)

> Write to a file asynchronously.

``` lua
fs.write(fd, offset, data, p)
```

---

## .writeSync(fd, offset, data)

> Write to a file.

``` lua
fs.writeSync(fd, offset, data)
```

---

## .mkdir(path, mode, callback)

> Create a new directory asynchronously.

``` lua
fs.mkdir(path, mode, p)
```

---

## .mkdirSync(path, mode)

> Create a new directory.

``` lua
fs.mkdir(path, mode)
```

---

## .mkdirp(path, mode, callback)

> Create a new directory asynchronously.  Creating any other folders needed.

``` lua
fs.mkdirp(path, mode, p)
```

---

## .mkdtemp(template, callback)

> ??

``` lua
fs.mkdtemp(template, p)
```

---

## .mkdtempSync(template)

> ??

``` lua
fs.mkdtempSync(template)
```

---

## .rmdir(path, callback)

> Remove a directory asynchronously.

``` lua
fs.rmdir(path, p)
```

---

## .rmdirSync(path)

> Remove a directory.

``` lua
fs.rmdir(path)
```

---

## .readdir(path, callback)

> Read a directory asynchronously.

``` lua
local dir = fs.readdir(path, p)
```

---

## .readdirSync(path)

> Read a directory.

``` lua
local dir = fs.readdirSync(path)
```

---

## .scandir(path, callback)

> Scan a directory asynchronously.

``` lua
local dir = fs.scandir(path, p)
```

---

## .scandirSync(path)

> Scan a directory.

``` lua
local dir = fs.scandirSync(path)
```

---

## .stat(path, callback)

> Get info on a file asynchronously.

``` lua
local stat = fs.stat(path, p)
```

---

## .statSync(path)

> Get info on a file.

``` lua
local stat = fs.statSync(path)
```

---

## .fstat(fd, callback)

> Get info on a file asynchronously.

``` lua
local stat = fs.fstat(fd, p)
```

---

## .fstatSync(fd)

> Get info on a file.

``` lua
local stat = fs.fstatSync(fd)
```

---

## .lstat(path, callback)

> ??

``` lua
local stat = fs.lstat(path, p)
```

---

## .lstatSync(path)

> ??

``` lua
local stat = fs.lstatSync(path)
```

---

## .rename(path, newPath, callback)

> Rename or move a file asynchronously.

``` lua
fs.rename(path, newPath, p)
```

---

## .renameSync(path, newPath)

> Rename or move a file.

``` lua
fs.renameSync(path, newPath)
```