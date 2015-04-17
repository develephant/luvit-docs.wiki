**_The core class offers some global tools like Emitters, Objects, and others._**

## core.Object</a>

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

## core.Emitter</a>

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

####Emitter Instance Methods

Method | Description
----- | -----------
**:on(name, callback)** | Listens for an event
**:once(name, callback)** | Runs event one time
**:emit(name, ...)** | Broadcast an event, with optional arguments
**:wrap(name)** | Binds the named method `self[name]` for use as a callback
**:removeListener(name, callback)** | Remove a listener
**:removeAllListeners(name)** | Remove all listeners for 'name' event
**:listeners(name)** | Get listeners for 'name' event
**:listenerCount(name)** | How many listening for 'name' event
**:missingHandlerType(name, ...)** | Handle defaults
---

## core.Error( err_message )</a>

> Creates structured error message type.

``` lua
--> Require Error class
local Error = require('core').Error

--> Create new Error instance
local err = Error:new("This is an error message.")
```

---

## core.instanceof(object, Class)

> Returns whether obj is instance of class or not.

``` lua
local core = require('core')

local object = core.Object:new()
local emitter = core.Emitter:new()

assert(core.instanceof(object, Object))
assert(not core.instanceof(object, Emitter))
```

---