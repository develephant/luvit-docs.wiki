**_Load the FS (file system) library:_**

**`local fs = require('fs')`**

_The **"Sync"** versions of the methods wait for a result before continuing._

---

## .open(path, flags, mode, callback)

> Open a file asynchronously.

``` lua
fs.open('/some/path/to/file.txt', 'w', nil, function( err, fd )
  if not err then
    --A file descriptor has been found and opened.
    p( fd )
  end
end )
```

**`callback` is required.** You can pass `nil` for both the `flag` and `mode` parameters to use the defaults.  The defaults are `r` for `flag` and '0644' for `mode`.

Flags | Description
---- | -----------
`r` | Read only.
`w` | Write. Clears file.
`a` | Append content.

---

## .openSync(path, flags, mode)

> Open a file. Returns a file descriptor.

``` lua
--== Open the file in 'read' mode.
local fd, err = fs.openSync('/some/path/to/file.txt', 'r')
if not err then
  --A file descriptor has been found and opened.
 p( fd )
end
```

You can pass `nil` for both the `flag` and `mode` parameters to use the defaults.

Flags | Description
---- | -----------
`r` | Read only.
`w` | Write. Clears file.
`a` | Append content.

---

## .close(fd, callback)

> Close a file asynchronously.

``` lua
fs.close(fd, function( err, closed ) 
  if closed then
    p('file closed')
  end
end )
```

---

## .closeSync(fd)

> Close a file.

``` lua
local closed, err = fs.close(fd)
if closed then
  p( 'file closed' )
end
```

---

## .read(fd [, size][, offset], callback)

> Read a file asynchronously.

``` lua
fs.read(fd, function( err, content )
  if not err then
    p( content )
  end
end)
```

---

## .readSync(fd [, size][, offset])

> Read a file.

``` lua
local content, err = fs.readSync(fd)
p( content )
```

---

## .unlink(path [, callback])

> Delete a file asynchronously.

``` lua
fs.unlink('/some/path/to/file.txt', function( err, result )
  if not err then
    p( result )
  end
end)
```

**The `result` will be "truthy" if the unlink was successful.**

---

## .unlinkSync(path)

> Delete a file.

``` lua
local result, err = fs.unlinkSync('/some/path/to/file.txt')
```

**The `result` will be "truthy" if the unlink was successful.**

---

## .write(fd [, offset], data, callback)

> Write to a file asynchronously.

``` lua
fs.write(fd, nil, "Here is some data", function( err, fd )
  if not err then
    p( fd )
  end
end)
```

**Pass `nil` for the `offset` parameter to use the default setting.** Notice that you receive the file descriptor back on success.  Enabling you to use it further if needed.

---

## .writeSync(fd, offset, data)

> Write to a file.

``` lua
local fd, err = fs.writeSync(fd, nil, "A happy message.")
```

**Pass `nil` for the `offset` parameter to use the default setting.** Notice that you receive the file descriptor back on success.  Enabling you to use it further if needed.

---

## .mkdir(path [, mode], callback)

> Create a new directory asynchronously.

``` lua
fs.mkdir('/home/user/libs', '0644', function( err, result )
  if not err then
    p( 'directory created' )
  end
end)
```

**Pass `nil` for the`mode` parameter to use the default setting.**

---

## .mkdirSync(path [, mode])

> Create a new directory.

``` lua
local result, err = fs.mkdir('home/user/deps')
if not err then
  p( 'directory created' )
end
```

---

## .mkdirp(path, mode, callback)

> Create a new directory asynchronously.  Creating any other folders needed.

``` lua
fs.mkdirp('/home/super/jelly', nil, function( err, msg )
  p( err, msg )
end )
```

**Pass `nil` for the`mode` parameter to use the default setting.**

---

## .mkdtemp(template, callback)

> Create a unique temporary directory asynchronously.

``` lua
fs.mkdtemp(template, function( err, dir_name )
  p( err, dir_name )
end )
```

To create a `template` parameter, simply decide on a prefix, and then add 6 X's at the end.  The X's will be automatically replaced with a unique id for the directory. For example:

``` lua
fs.mkdtemp('myprefix_XXXXXX', function( err, dir_name )
  if not err then
    p( 'temp directory is named: ' .. dir_name )
    --> possible output: "temp directory is named: myprefix_gzE5Ny"
  end
end )
```

The temp folder will be created relative to where you start your Luvit app.  

---

## .mkdtempSync(template)

> Create a unique temporary directory.

``` lua
local msg. err = fs.mkdtempSync(template)
```

---

## .rmdir(path, callback)

> Remove a directory asynchronously.

``` lua
fs.rmdir('/some/path/to/files', function( err, success )
  p( err, success )
end )
```

---

## .rmdirSync(path)

> Remove a directory.

``` lua
local success, err = fs.rmdirSync('/some/path/to/folder')
```

---

## .readdir(path, callback)

> Read a directory asynchronously.

``` lua
fs.readdir('/home/luvin/app', function( err, dir_arr )
  if not err then
    for _, item in ipairs( dir_arr ) do
      p( item )
    end
  end
end )
```

---

## .readdirSync(path)

> Read a directory.

``` lua
local dir_arr, err = fs.readdirSync('/home/luvin/app')
```

---

## .scandir(path, callback)

> Scan a directory asynchronously.

``` lua
fs.scandir('/some/path/to/folder', function( err, iterator )
  if not err then
    while true do
      local item = iterator()
      if item == nil then break end
      p( item )
    end
  end
end)
```

---

## .scandirSync(path)

> Scan a directory.

``` lua
local iterator, err = fs.scandirSync('/some/path/to/folder')
```

See **scandir** above for example output from the iterator.

---

## .stat(path, callback)

> Get file status asynchronously.

``` lua
fs.stat('/some/path/to/file.txt', function( err, stat_tbl ) 
  if not err then
    p( stat_tbl )
  end
end )
```

---

## .statSync(path)

> Get file status.

``` lua
local stat_tbl, err = fs.statSync('/some/path/to/file.txt')
if not err then
  p( stat_tbl )
end
```

---

## .fstat(fd, callback)

> Get file status asynchronously.

``` lua
fs.fstat(fd, function( err, msg ) 
  p( err, msg )
end)
```

---

## .fstatSync(fd)

> Get file status.

``` lua
local status, err = fs.fstatSync(fd)
```

---

## .lstat(path, callback)

> Get file status asynchronously.

``` lua
fs.lstat('/some/path/to/file.txt', function( err, status )
  p( err, status )
end)
```

---

## .lstatSync(path)

> Get file status.

``` lua
local status, err = fs.lstatSync('/some/path/to/file.txt')
```

---

## .rename(path, newPath, callback)

> Rename or move a file asynchronously.

``` lua
fs.rename('/some/path/file.txt', '/some/path/info.txt', function( err, msg ) 
  p( err, msg )
end)
```

---

## .renameSync(path, newPath)

> Rename or move a file.

``` lua
local msg, err = fs.renameSync('/some/path/file.txt', '/some/path/info.txt')
```

---

## .fsync(fd, callback)

> Sync a file asynchronously.

``` lua
fs.fsync(fd, function( err, msg )
  p( err, msg )
end )
```

---

## .fsyncSync(fd)

> Sync a file.

``` lua
local msg, err = fs.fsyncSync(fd)
```

---

## .fdatasync(fd, callback)

> Synchronize a file's in-core state with storage device asynchronously.

``` lua
fs.fdatasync(fd, function( err, msg )
  p( err, msg )
end)
```

---

## .fdatasyncSync(fd)

> Synchronize a file's in-core state with storage device.

``` lua
local msg, err = fs.fdatasyncSync(fd)
```

---

## .ftruncate(fd, offset, callback)

> Truncate a file asynchronously.

``` lua
fs.ftruncate(fd, offset, function( err, msg )
  p( err, msg )
end)
```

---

## .ftruncateSync(fd, offset)

> Truncate a file.

``` lua
local msg, err = fs.ftruncateSync(fd, 0)
```

---

## .sendfile(outFd, inFd, offset, length, callback)

> Transfer data between file descriptors asynchronously.

``` lua
fs.sendfile(outFd, inFd, offset, length, function( err, msg ) 
  p( err, msg )
end )
```

---

## .sendfileSync(outFd, inFd, offset, length)

> Transfer data between file descriptors.

``` lua
local msg, err = fs.sendfileSync(outFd, inFd, offset, length)
```

---

## .access(path, flags, callback)

> Check real user's permissions for a file asynchronously.
 
``` lua
fs.access('/home/users/text.txt', 'rw', function( err, msg )
  p( err, msg )
end)
```

---

## .accessSync(path, flags)

> Check real user's permissions for a file.

``` lua
local msg, err = fs.accessSync('/home/users/text.txt', 'r')
```

---

## .chmod(path, mode, callback)

> CHMOD a file asynchronously.

``` lua
fs.chmod('/home/fun/food', '0644', function( err, msg )
  p( err, msg ) 
end )
```

---

## .chmodSync(path, mode)

> CHMOD a file.

``` lua
local msg, err = fs.chmodSync('/home/fun/food', '0644')
```

---

## .fchmod(fd, mode, callback)

> CHMOD a file asynchronously.

``` lua
fs.fchmod(fd, '0644, function( err, msg) 
  p( err, msg )
end )
```

---

## .fchmodSync(fd, mode)

> CHMOD a file.

``` lua
local msg, err = fs.fchmodSync(fd, '0644')
```

---

## .utime(path, atime, mtime, callback)

> Change file last access and modification times asynchronously.

``` lua
fs.utime(path, 12343234, 76545385, function( err, msg)
  p( err, msg )
end )
```

---

## .utimeSync(path, atime, mtime)

> Change file last access and modification times.

``` lua
local msg, err = fs.utimeSync(path, 12343234, 76545385)
```

---

## .futime(fd, atime, mtime, callback)

> Change file last access and modification times asynchronously.

``` lua
fs.futime(fd, 12343234, 76545385, function( err, msg)
  p( err, msg )
end )
```

---

## .futimeSync(fd, atime, mtime)

> Change file last access and modification times.

``` lua
local res, err = fs.futimeSync(fd, 12343234, 76545385)
```

---

## .link(path, newPath, callback)

> Create a file link asynchronously.

``` lua
fs.link('/home/user/info','/usr/local/assets', function( err, msg )
  p( err, msg )
end
```

---

## .linkSync(path, newPath)

> Create a file link.

``` lua
local msg, err = fs.linkSync('/home/user/info','/usr/local/assets')
```

---

## .symlink(path, newPath, options, callback)

> Create a file symlink asynchronously.

``` lua
fs.symlink('/home/user/info','/home/user/assets', options, function( err, msg )
  p( err, msg )
end )
```

---

## .symlinkSync(path, newPath, options)

> Create a file symlink.

``` lua
local link, err = fs.symlinkSync('/home/user/info','/home/user/assets', options)
```

---

## .readlink(path, callback)

> Read a file link asynchronously.

``` lua
fs.readlink('/home/user/info', function( err, msg )
  p( err, msg )
end)
```

---

## .readlinkSync(path)

> Read a file link.

``` lua
local link, err = fs.readlinkSync('/home/user/info')
```

---

## .chown(path, uid, gid, callback)

> CHOWN a file asynchronously.

``` lua
fs.chown(path, uid, gid, function( err, msg ) 
  p( err, msg )
end )
```

---

## .chownSync(path, uid, gid)

> CHOWN a file.

``` lua
local msg, err = fs.chownSync(path, uid, gid)
```

---

## .fchown(fd, uid, gid, callback)

> CHOWN a file asynchronously.

``` lua
fs.fchown(fd, uid, gid, function( err, msg )
  p( err, msg )
end)
```

---

## .fchownSync(fd, uid, gid)

> CHOWN a file.

``` lua
local msg, err = fs.fchownSync(fd, uid, gid)
```

---

## .readfile(path, callback)

> Read a file asynchronously.

``` lua
fs.readfile(path, function( err, content ) 
  if not err then
    p( content )
  end
end )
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
fs.writefile('/home/user/info.txt', 'Hello you', function( err, written ) 
  p( err, written )
end )
```

---

## .writefileSync(path, data)

> Writes to a file.

``` lua
local ok, err = fs.writefileSync(path, data)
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