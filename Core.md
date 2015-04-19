**_Load the Core module._**

`local core = require('core')`

## .Object</a>

> The base Object Class.  Extend to create new Objects.

``` lua
--> Extend Object
local MyObject = core.Object:extend()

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

## .Emitter</a>

> The Emitter Class.  Extend to create new Emitters.

``` lua
--> Extend Emitter
local MyEmitter = core.Emitter:extend()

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

#  Emitter Instance Methods

## :on(name, callback)

> Add an event listener to the emitter.

``` lua
myInstance:on('data', function(data) 
 p( data )
end)
```

---

## :once(name, callback)

> Run an event listener on the emitter one time.

``` lua
myInstance:once('data', function(data) 
 p( data )
end)
--Will not run again.
```

---

## :emit(name, ...)

> Emit an event from the emitter.

``` lua
myInstance:emit('data', {username="Jim"})
```

---

## :wrap(name)

> Binds the named method `self[name]` for use as a callback.

``` lua
myInstance:emit('data', {username="Jim"})
```

---

## :removeListener(name, callback)

> Remove a listener.

``` lua
myInstance:emit('data', {username="Jim"})
```

Method | Description
-----: | -----------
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

## .Error( err_message )</a>

> Creates structured error message type.

``` lua
--> Require Error class
local Error = core.Error

--> Create new Error instance
local err = Error:new("This is an error message.")
```

---

## .instanceof(object, Class)

> Returns whether obj is instance of class or not.

``` lua
local object = core.Object:new()
local emitter = core.Emitter:new()

assert(core.instanceof(object, Object))
assert(not core.instanceof(object, Emitter))
```