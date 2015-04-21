**_Load the Timer library:_**

**`local timer = require('timer')`**

## .setTimeout(delay, callback [, ...])

> Start one-shot timer.  Callback called on timeout.

``` lua
local handle = timer.setTimeout(10000, function()
  p( 'all done' )
end)
```

_Delay is in milliseconds._

---

## .setInterval(interval, callback [, ...])

> Start a continuous timer.  Callback called on interval.

``` lua
local handle = timer.setInterval(5000, function()
  p( 'interval' )
end)
```

_Interval is in milliseconds._

---

## .clearInterval(timer_handle)

> Stop and clears the timer referenced in the handle.

``` lua
timer.clearInterval(handle)
```

---