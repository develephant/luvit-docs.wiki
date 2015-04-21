**_Access the Global Process:_**

**`process`**

The `process` is a **global** property that can be accessed anywhere.

## process

> The running global process.

``` lua
--> Get process ID
local pid = process.pid

--> Get a reference to stdout
local stdout = process.stdout

--> Kill the running process
process.kill(pid)
```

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

---

## .exit([code])

> Exit the main process with status code.

``` lua
process.exit()
```

**`code` defaults to 0**

---

## .kill(pid [, signal])

> Kill the process by PID, with signal.

``` lua
process.kill(123)
```

**`signal` defaults to 'sigterm'.**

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
