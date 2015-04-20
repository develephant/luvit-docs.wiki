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
nano main.lua
```

Add the following:

``` lua
local App = require('core').Emitter:extend()
function App:initialize()

end

exports.App = App
```