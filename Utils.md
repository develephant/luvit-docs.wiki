**_Load the Utils library:_**

**`local utils = require('utils')`**

## .bind(func, self, ...)</a>

> :scream_cat: 

``` lua
function MyEmitter:initialize(device)
  local onOpen = utils.bind(self.onOpen, self)
  FS.open(device, onOpen)
end

function MyEmitter:onOpen(fd)
  --do work
end
```

---

## .noop(err)</a>

> :scream_cat: 

``` lua
local noop = utils.noop
function doSomething()
  return noop()
end
```

---

## utils.adapt(c, fn, ...)</a>

> :scream_cat: 

``` lua
-- Need example
```