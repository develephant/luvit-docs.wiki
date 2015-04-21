**_Load the Process library:_**

**`local process = require('process')`**

## process

> The running process meta. Global.

``` lua
--> Get process ID
local pid = process.pid

--> Get a reference to stdout
local stdout = process.stdout

--> Kill the running process
process.kill(pid)
```

## .exit(code)

> Exit the main process with status code.

``` lua
process.exit(0)
```

---

## .kill(pid [, signal])

> Kill the process by PID, with signal.

``` lua
process.kill(123)
```

Default `signal` is 'sigterm'.

---

## .on(name, callback)

> Set up a process listener.

``` lua
process.on('error', function()
  p('bummer')
end)
```

---

## .removeListener(name)

> Remove the process listener.

``` lua
process.removeListener('error')
```

---

## .nextTick(...)

> :scream_cat: 

``` lua
process.nextTick(...)
```

---

####Process Properties

Name | Description
-----: | -----------
`argv` | get `args`
`env` | The current environment
`pid` | Get the running process PID
`stdin` | Reference to `stdin`
`stdout` | Reference to `stdout`
`stderr` | Reference to `stderr`
`exitCode` | get or set exit code

