**_Creates a new Buffer of specified length._**

`local buffer = require('buffer')`

## :new(length)

> Create a new Buffer instance of length(??)

``` lua
local buffer = require('buffer'):new(1024)
```

---

## :inspect()

> Inspect the Buffer instance

``` lua
local buff = buffer:inspect()
p( buff )
```

---

## :toString(i, j)

> Output the buffer, with optional offset.

``` lua
local buffer_str = buffer:toString()
p( buffer_str )
```

---

####Buffer Read Methods

Method | Description
----- | -----------
**:readUInt8(offset)** | ??
**:readInt8(offset)** | ??
**:readUInt16LE(offset)** | ??
**:readUInt16BE(offset)** | ??
**:readInt16LE(offset)** | ??
**:readInt16BE(offset)** | ??
**:readUInt32LE(offset)** | ??
**:readUInt32BE(offset)** | ??
**:readInt32LE(offset)** | ??
**:readInt32BE(offset)** | ??

``` lua
local b = buffer:readInt16LE()
```