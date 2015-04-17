**_Buffer._**

## Buffer:new(length)</a>

> Create a new Buffer instance of length(??)

``` lua
local buffer = require('buffer'):new(1024)
```

---

## Buffer:inspect()</a>

> Inspect the Buffer instance

``` lua
local buff = buffer:inspect()
p( buff )
```

---

## Buffer:toString(i, j)</a>

> Output the buffer, with optional offset.

``` lua
local buffer_str = buffer:toString()
p( buffer_str )
```

---

####Buffer Read Methods

Method | Description
----- | -----------
**:readUInt8** | ??
**:readInt8** | ??
**:readUInt16LE** | ??
**:readUInt16BE** | ??
**:readInt16LE** | ??
**:readInt16BE** | ??
**:readUInt32LE(offset)** | ??
**:readUInt32BE(offset)** | ??
**:readInt32LE(offset)** | ??
**:readInt32BE(offset)** | ??

