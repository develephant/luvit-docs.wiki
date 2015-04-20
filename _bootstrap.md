# Bootstrapping your app

``` bash
mkdir app
cd app
nano init.lua
```

Add the following: `return require('./lib/app').App`

``` bash
mkdir libs
cd libs
nano main.lua
```

Add the following:

``` lua
local App = require('core').Emitter:extend()
function App:initialize()
  print "Hello App"
  self:start()
end

function App:start()
  print('timer started')
  local timer = require('timer')
  t = timer.setInterval(3000, function()
    print('tick')
  end)
end

return App
```