**_Load the FS (file system) library:_**

**`local fs = require('fs')`**

_The **"Sync"** versions of the methods wait for a result before continuing._

---

## .open(path [, flags][, mode][, callback])

> Open a file asynchronously. Returns a file descriptor.

``` lua
fs.open('/some/path/to/file.txt', 'w', '0644', function( err, fd )
  if not err then
    p( fd )
  end
end )
```

---

## .openSync(path [, flags][, mode])

> Open a file. Returns a file descriptor.

``` lua
local fd = fs.openSync('/some/path/to/file.txt')
```

---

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

## .read(fd [, size][, offset][, callback])

> Read a file asynchronously.

``` lua
fs.read(fd, nil, nil, function( err, data )
  if not err then
    p( data )
  end
end)
```

---

## .readSync(fd [, size][, offset])

> Read a file.

``` lua
local data = fs.readSync(fd)
```

---

## .unlink(path [, callback])

> Delete a file asynchronously.

``` lua
fs.unlink(path, function( err )
  p( err )
end)
```

---

## .unlinkSync(path)

> Delete a file.

``` lua
fs.unlinkSync(path)
```

---

## .write(fd [, offset], data, callback)

> Write to a file asynchronously.

``` lua
fs.write(fd, 0, "Here is some data", function( err, written )
  if not err then
    p( written )
  end
end)
```

---

## .writeSync(fd, offset, data)

> Write to a file.

``` lua
fs.writeSync(fd, 0, "A happy message.")
```

---

## .mkdir(path [, mode], callback)

> Create a new directory asynchronously.

``` lua
fs.mkdir('libs', '0644', function( err )
  p( err )
end)
```

---

## .mkdirSync(path [, mode])

> Create a new directory.

``` lua
fs.mkdir('deps')
```

---

## .mkdirp(path, mode, callback)

> Create a new directory asynchronously.  Creating any other folders needed.

``` lua
fs.mkdirp(path, mode, p)
```

---

## .mkdtemp(template, callback)

> Create a unique temporary directory asynchronously.

``` lua
fs.mkdtemp(template, p)
```

---

## .mkdtempSync(template)

> Create a unique temporary directory.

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

> Get file status asynchronously.

``` lua
local status = fs.stat(path, p)
```

---

## .statSync(path)

> Get file status.

``` lua
local status = fs.statSync(path)
```

---

## .fstat(fd, callback)

> Get file status asynchronously.

``` lua
local status = fs.fstat(fd, p)
```

---

## .fstatSync(fd)

> Get file status.

``` lua
local status = fs.fstatSync(fd)
```

---

## .lstat(path, callback)

> Get file status asynchronously.

``` lua
local status = fs.lstat(path, p)
```

---

## .lstatSync(path)

> Get file status.

``` lua
local status = fs.lstatSync(path)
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

---

## .fsync(fd, callback)

> Sync a file asynchronously.

``` lua
fs.fsync(fd, p)
```

---

## .fsyncSync(fd)

> Sync a file.

``` lua
fs.fsyncSync(fd)
```

---

## .fdatasync(fd, callback)

> Synchronize a file's in-core state with storage device asynchronously.

``` lua
fs.fdatasync(fd, p)
```

---

## .fdatasyncSync(fd)

> Synchronize a file's in-core state with storage device.

``` lua
fs.fdatasyncSync(fd)
```

---

## .ftruncate(fd, offset, callback)

> Truncate a file asynchronously.

``` lua
fs.ftruncate(fd, offset, p)
```

---

## .ftruncateSync(fd, offset)

> Truncate a file.

``` lua
fs.ftruncateSync(fd, offset)
```

---

## .sendfile(outFd, inFd, offset, length, callback)

> Transfer data between file descriptors asynchronously.

``` lua
fs.sendfile(outFd, inFd, offset, length, p)
```

---

## .sendfileSync(outFd, inFd, offset, length)

> Transfer data between file descriptors.

``` lua
fs.sendfileSync(outFd, inFd, offset, length)
```

---

## .access(path, flags, callback)

> Check real user's permissions for a file asynchronously.
 
``` lua
fs.access(path, flags, p)
```

---

## .accessSync(path, flags)

> Check real user's permissions for a file.

``` lua
fs.accessSync(path, flags)
```

---

## .chmod(path, mode, callback)

> CHMOD a file asynchronously.

``` lua
fs.chmod(path, mode, p)
```

---

## .chmodSync(path, mode)

> CHMOD a file.

``` lua
fs.chmodSync(path, mode)
```

---

## .fchmod(fd, mode, callback)

> CHMOD a file asynchronously.

``` lua
fs.fchmod(fd, mode, p)
```

---

## .fchmodSync(fd, mode)

> CHMOD a file.

``` lua
fs.fchmodSync(fd, mode)
```

---

## .utime(path, atime, mtime, callback)

> Change file last access and modification times asynchronously.

``` lua
fs.utime(path, atime, mtime, p)
```

---

## .utimeSync(path, atime, mtime)

> Change file last access and modification times.

``` lua
fs.utimeSync(path, atime, mtime)
```

---

## .futime(fd, atime, mtime, callback)

> Change file last access and modification times asynchronously.

``` lua
fs.futime(fd, atime, mtime, p)
```

---

## .futimeSync(fd, atime, mtime)

> Change file last access and modification times.

``` lua
fs.futimeSync(fd, atime, mtime)
```

---

## .link(path, newPath, callback)

> Create a file link asynchronously.

``` lua
fs.link(path, newPath, p)
```

---

## .linkSync(path, newPath)

> Create a file link.

``` lua
fs.linkSync(path, newPath)
```

---

## .symlink(path, newPath, options, callback)

> Create a file symlink asynchronously.

``` lua
fs.symlink(path, newPath, options, p)
```

---

## .symlinkSync(path, newPath, options)

> Create a file symlink.

``` lua
fs.symlinkSync(path, newPath, options)
```

---

## .readlink(path, callback)

> Read a file link asynchronously.

``` lua
fs.readlink(path, p)
```

---

## .readlinkSync(path)

> Read a file link.

``` lua
fs.readlinkSync(path)
```

---

## .chown(path, uid, gid, callback)

> CHOWN a file asynchronously.

``` lua
fs.chown(path, uid, gid, p)
```

---

## .chownSync(path, uid, gid)

> CHOWN a file.

``` lua
fs.chownSync(path, uid, gid)
```

---

## .fchown(fd, uid, gid, callback)

> CHOWN a file asynchronously.

``` lua
fs.fchown(fd, uid, gid, p)
```

---

## .fchownSync(fd, uid, gid)

> CHOWN a file.

``` lua
fs.fchownSync(fd, uid, gid)
```

---

## .readfile(path, callback)

> Read a file asynchronously.

``` lua
local file = fs.readfile(path, p)
```

---

## .readfileSync(path)

> Read a file.

``` lua
local file = fs.readfileSync(path)
```

---

## .writefile(path, data, callback)

> Write to a file asynchronously.

``` lua
fs.readfile(path, data, p)
```

---

## .writefileSync(path, data)

> Writes to a file.

``` lua
fs.writefileSync(path, data)
```

---

# fs.WriteStream

:scream_cat:

## :new(path, options)

> Create a new WriteStream instance.

``` lua
local options = {
  fd = fd
}
local ws = fs.WriteStream:new('/assets/docs.txt', options)
```

### Options

Option | Description
------: | ----------
`fd` | File descriptor
`flags` | :scream_cat:
`mode` | :scream_cat:
`start` | :scream_cat:

---

## :open(callback)

> Open the WriteStream instance.

``` lua
ws:open( function(err) 
  if not err then
    p( 'write stream open' )
  end
end )
```

## :close()

> Close the WriteStream instance.

``` lua
ws:close()
```

## :destroy()

> Destroy the WriteStream instance.

``` lua
ws:destroy()
```

# fs.WriteStreamSync

:scream_cat: 

## :new(path, options)

> Create a new WriteStreamSync instance.

``` lua
local ws = fs.WriteStreamSync:new('/assets/docs.txt', { fd = fd })
```

## :open(callback)

> Open the WriteStreamSync instance.

``` lua
ws:open(p)
```

## :close()

> Close the WriteStreamSync instance.

``` lua
ws:close()
```

## :destroy()

> Destroy the WriteStreamSync instance.

``` lua
ws:destroy()
```

# fs.ReadStream

:scream_cat: 

## .createReadStream(path, options)

> Create a new ReadStream instance.

``` lua
local options = {
  fd = fd,
  offset = 0
}
local rs = fs.createReadStream:new('/assets/docs.txt', options)
```

### Options

Option | Description
------: | ----------
`fd` | File descriptor
`mode` | :scream_cat: 
`offset` | :scream_cat:
`chunkSize` | :scream_cat:
`length` | :scream_cat:

---

## :open(callback)

> Open the ReadStream instance.

``` lua
rs:open(function( err )
  if not err then
    p( 'stream is open' )
  end
end)
```

---

## :close()

> Close a new ReadStream instance.

``` lua
rs:close()
```

---

## :destroy(err)

> Destroy a ReadStream instance.

``` lua
rs:destroy(err)
```

