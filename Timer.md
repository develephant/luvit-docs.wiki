**_Load the Timer library:_**

**`local timer = require('timer')`**

## .setTimeout(delay [, callback][, ...])

> Start one-shot timer.  Callback called on timeout.

``` lua
local handle = timer.setTimeout(10000, p('done'))
```

---

## .setInterval(interval, callback[, ...])

> Start a continuous timer.  Callback called on interval.

``` lua
local handle = timer.setInterval(5000, p('tick'))
```

---

## .clearInterval(timer_handle)

> Stop and clears the timer referenced in the handle.

``` lua
timer.clearInterval(handle)
```

---