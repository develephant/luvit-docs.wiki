**_Load the Buffer library:_**

**`local Buffer = require('buffer').Buffer`**

_Note the `.Buffer` on the `require`._

## :new(length)

> Create a new Buffer instance of length.

``` lua
local myBuff = Buffer:new(4)
```

---

## :inspect()

> Inspect the Buffer instance

``` lua
local buff = myBuff:inspect()
p( buff )
```

---

## :toString(i, j)

> Output the buffer, with optional offset.

``` lua
local buffer_str = myBuff:toString()
p( buffer_str )
```

---

## :readUInt8(offset)

> Read from the buffer.

``` lua
local data = myBuf:readUInt8(2)
```

---

####Buffer Read Methods

Method | Description
-----: | -----------
**:readUInt8(offset)** | :scream_cat: 
**:readInt8(offset)** | :scream_cat:
**:readUInt16LE(offset)** | :scream_cat:
**:readUInt16BE(offset)** | :scream_cat:
**:readInt16LE(offset)** | :scream_cat:
**:readInt16BE(offset)** | :scream_cat:
**:readUInt32LE(offset)** | :scream_cat:
**:readUInt32BE(offset)** | :scream_cat:
**:readInt32LE(offset)** | :scream_cat:
**:readInt32BE(offset)** | :scream_cat:

``` lua
local b = myBuff:readInt16LE(0)
```