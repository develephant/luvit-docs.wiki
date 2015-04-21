**_Load the Env library:_**

**`local env = require('env')`**

## .keys()

> Returns a list of `env` keys.

``` lua
local keys_arr = env.keys()
for _, key in ipairs( keys_arr ) do
  p( env.get(key) ) --prints key value
end
```

---

## .set(name, value)

> Set an `env` key.

``` lua
env.set('id','1234')
```

---

## .get(name)

> Get an `env` key by name.

``` lua
local value = env.get('id')
```

---

## .unset(name)

> Clear an `env` key/value by name.

``` lua
env.unset('id')
```

---