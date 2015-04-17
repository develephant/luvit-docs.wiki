**_The core class offers some global tools like Emitters, Objects, and others._**

## core.Object

> The base Object Class.  Extend to create new Objects.

``` lua
local MyObject = require('core').Object:extend()
function MyObject:initialize( ... )
  self.name = "myobject"
end
function MyObject:getName()
  return self.name
end
--> Create instance
local myInstance = MyObject:new()
p( myInstance:getName() ) -->'myobject'
```