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
nano app.lua
```

Add the following:

``` lua
local App = require('core').Emitter:extend()
function App:initialize()
  print "Hello App"
  self:start()
end

function App:start()
  local timer = require('timer')
  t = timer.setInterval(3000, function()
    print('tick')
  end)
  print('timer running')
end

return App
```

## Micro framework example

Create the following dir structure:

``` bash
root
  app
    libs
      Engine.lua
    init.lua
```

### init.lua

``` lua
--======================================================================--
--== App Options
--======================================================================--
local options = 
{
	tick_delay = 1000,
	main_class = 'Engine'
}
--======================================================================--
--== App
--======================================================================--
local App = require('core').Emitter:extend()

function App:initialize( options )
	print 'hello app'

	self.tick_timer = nil
	self.tick_delay = options.tick_delay or 1000

	--Init the main class
	local main_class = options.main_class or 'Engine'
	require('./libs/'..main_class):new( self )

	self:start()
end

function App:start()
	self.tick_timer = require('timer').setInterval(self.tick_delay, function()
		self:emit('tick')	
	end)
end

function App:stop()
	timer.clearInterval( self.tick_timer )
end

return App:new( options )
```

### libs/Engine.lua

``` lua
--======================================================================--
--== Engine
--======================================================================--
local Engine = require('core').Emitter:extend()
--======================================================================--
--== requires
--======================================================================--
local math = require('math')
--======================================================================--
--== Methods
--======================================================================--
function Engine:initialize( App )
	self.App = App

	self.App:on('tick', function()
		self:doRandom()
	end)
end

function Engine:doRandom()
	p( math.random() )
end

return Engine
```

---

Run the app by making sure you're in the root directory holding the `app` folder and then run `luvit app`.