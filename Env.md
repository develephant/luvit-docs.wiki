**_Load the Env module._**

`local env = require('env')`

## .keys()

> Returns a list of `environment` keys.

``` lua
local keys_arr = env.keys()
for _, key in ipairs( keys_arr ) do
  p( env.get(key) ) --prints key value
end
```

---

## .set(name, value)

> Set an `environment` key.

``` lua
env.set('id','1234')
```

---

## .get(name)

> Get an `environment` key by name.

``` lua
local value = env.get('id')
```

---

## .unset(name)

> Clear an `environment` key/value by name.

``` lua
env.unset('id')
```

---