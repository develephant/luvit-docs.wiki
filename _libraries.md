## Creating a Library

Building libraries for Luvit is fairly simple.  Let's start with a bare-bones library.

```
mylib 
  init.lua
  libs
    main.lua
```

In the `init.lua` enter the following:

`return require('./libs/main)`

And save the file.  You can add anything you want to this file for initialization, but we'll keep it brief for now.  The `init.lua` file can actually be all you need for a basic library.  In this case it will find our `main.lua` and feed it to Luvit for digesting.  Yummy.

> When building libraries it's important to remember to build towards Luvit's strength; which is its non-blocking loop.  If you are sure to use the Luvit API then you should be pretty safe.  But remember, blocking is bad, so always be mindful of it when building your libaries.

Now, back to our library.  Open up the `main.lua` and add the following. We're going to build a quick [Emitter](Core#emitter) class. This is one the more used classes, so you'll see this idiom often:

``` lua
local MyLib = require('core').Emitter:extend()
function MyLib:initialization()
  self.random = require('math').random
  p( 'MyLib ready.' )
end

function MyLib:rollDice( amount, sides )
  local roll = 0
  for d=1, amount do
      roll = roll + self.random( 1, sides )
  end
  return roll
end

return MyLib
```

Now we can use and distribute this library in our (and others) Luvit applications, and roll some dice:

``` lua
--Some other file...

--== Roll one 20 sided die.
local mylib = require('mylib'):new()
p( mylib:rollDice( 1, 20 ) )
```

---

## Share your library

Using **Lit** -- which is a package manager, plus some other tools -- and some specially formatted files, you can add your library to the Luvit ecosystem for other developers to use.

:construction: 