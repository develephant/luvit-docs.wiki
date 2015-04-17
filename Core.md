**_The core class offers some global tools like Emitters, Objects, and others._**

## core.Emitter

> The Emitter Class.  Extend to create new Emitters.

``` lua
local Emitter = require('core').Emitter
local MyEmitter = Emitter:extend()
function MyEmitter:initialize( ... )
  self.name = "emitter"
end

local myInstance = MyEmitter:new()
```