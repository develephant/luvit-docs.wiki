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