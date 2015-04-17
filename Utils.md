**_The utils class offers a couple of tools._**

`local utils = require('utils')`

## .bind(func, self, ...)</a>

> ??

``` lua
function MyEmitter:initialize(device)
  local onOpen = bind(onOpen, self)
  FS.open(device, onOpen)
end

function MyEmitter:onOpen(fd)
  --do work
end
```

---

## .noop(err)</a>

> ??

``` lua
local noop = utils.noop
function doSomething()
  return noop()
end
```

---

## utils.adapt(c, fn, ...)</a>

> ??

``` lua
-- Need example
```