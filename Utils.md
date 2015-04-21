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

> A no-op (non operation). 

``` lua
function doSomething(flag)
  if flag = 'a' then
    return 'a'
  else
    return noop()
  end
```

---

## utils.adapt(c, fn, ...)</a>

> :scream_cat: 

``` lua
-- Need example
```