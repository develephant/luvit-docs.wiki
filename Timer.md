**_Load the Timer library:_**

**`local timer = require('timer')`**

## .setTimeout(delay, callback [, ...])

> Start one-shot timer.  Callback called on timeout.

``` lua
local handle = timer.setTimeout(10000, function()
  p( 'all done' )
end)
```

**`delay` is in milliseconds. `callback` required.**

---

## .setInterval(interval, callback [, ...])

> Start a continuous timer.  Callback called on interval.

``` lua
local handle = timer.setInterval(5000, function()
  p( 'interval' )
end)
```

**`interval` is in milliseconds. `callback` required.**

---

## .clearInterval(timer_handle)

> Stop and clears the timer referenced in the handle.

``` lua
timer.clearInterval(handle)
```

_You can get a handle when you use `setInterval` or `setTimeout`.  See above._

---