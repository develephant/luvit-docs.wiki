**_Load the Buffer library:_**

**`local Buffer = require('buffer').Buffer`**

_Note the `.Buffer` on the `require`._

## :new(length)

> Create a new Buffer instance of length.

``` lua
local myBuff = Buffer:new(128)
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

## :readInt8(offset)

> Read from the buffer.

``` lua
local data = myBuf:readInt8(2)
```

---

## :readUInt16LE(offset)

> Read from the buffer.

``` lua
local data = myBuf:readUInt16LE(1)
```

---

## :readUInt16BE(offset)

> Read from the buffer.

``` lua
local data = myBuf:readUInt16BE(1)
```

---

## :readInt16LE(offset)

> Read from the buffer.

``` lua
local data = myBuf:readInt16LE(1)
```

---

## :readInt16BE(offset)

> Read from the buffer.

``` lua
local data = myBuf:readInt16BE(1)
```

---

## :readUInt32LE(offset)

> Read from the buffer.

``` lua
local data = myBuf:readUInt32LE(3)
```

---

## :readUInt32BE(offset)

> Read from the buffer.

``` lua
local data = myBuf:readUInt32BE(3)
```

---

## :readInt32LE(offset)

> Read from the buffer.

``` lua
local data = myBuf:readInt32LE(3)
```

---

## :readInt32BE(offset)

> Read from the buffer.

``` lua
local data = myBuf:readInt32BE(3)
```
