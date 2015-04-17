**_The core class offers some global tools like Emitters, Objects, and others._**

+ [Object](#core-object)
+ [Emitter](#core-emitter)
+ [Error](#core-error)
+ [instanceof](#core-instanceof)

## core.Object <a id="core-object"></a>

> The base Object Class.  Extend to create new Objects.

``` lua
--> Extend Object
local MyObject = require('core').Object:extend()

--> Add 'init' method
function MyObject:initialize( ... )
  self.name = "myobject"
end

--> Add methods
function MyObject:getName()
  return self.name
end

--> Create instance
local myInstance = MyObject:new()

--> Call instance method
p( myInstance:getName() ) -->'myobject'
```

---

## core.Emitter <a id="core-emitter"></a>

> The Emitter Class.  Extend to create new Emitters.

``` lua
--> Extend Emitter
local MyEmitter = require('core').Emitter:extend()

--> Add 'init' method
function MyEmitter:initialize( ... )
  self.name = "emitter"
end

--> Add methods
function MyEmitter:getName()
  return self.name
end

--> Create instance
local myInstance = MyEmitter:new()

--> Add listener
myInstance:on("get-name", function()
  p( self:getName() )
end)

--> Add 'run-once' listener
myInstance:once("get-name", function()
  p( self:getName() )
end)

--> Emit message
myInstance:emit("get-name")

--> 'emitter'
```

---

## core.Error( err_message ) <a id="core-error"></a>

> Creates structured error message type.

``` lua
--> Require Error class
local Error = require('core').Error

--> Create new Error instance
local err = Error:new("This is an error message.")
```

---

## core.instanceof(object, Class) <a id="core-instanceof"></a>

> Returns whether obj is instance of class or not.

``` lua
local core = require('core')

local object = core.Object:new()
local emitter = core.Emitter:new()

assert(core.instanceof(object, Object))
assert(not core.instanceof(object, Emitter))
```

---