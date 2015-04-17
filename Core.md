**_The core class offers some global tools like Emitters, Objects, and others._**

## core.Emitter

> The Emitter Class.  Extend to create new Emitters.

``` lua
local MyEmitter = require('core').Emitter:extend()
function MyEmitter:initialize( ... )
  self.name = "emitter"
end
function MyEmitter:getName()
  return self.name
end
--> Create instance
local myInstance = MyEmitter:new()
p( myInstance:getName() ) -->'emitter'
```

