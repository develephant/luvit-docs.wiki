# Bootstrapping your app

``` bash
mkdir app
cd app
nano init.lua
```

Add the following: `return require('./lib/app'):new()`

``` bash
mkdir libs
cd libs
nano app.lua
```

Add the following:

``` lua
local App = require('core').Emitter:extend()
function App:initialize()
  print "Hello App"
  self:start()
end

function App:start()
  local timer = require('timer')
  t = timer.setInterval(3000, function()
    print('tick')
  end)
  print('timer running')
end

return App
```

## Micro framework example

Create the following dir structure:

``` bash
app
  libs
    engine.lua
  init.lua
```