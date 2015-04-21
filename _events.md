:construction: 

## Process

### error

> An error has occurred on the process.

``` lua
process:on('error', function( err )
  p( err )
end )
```

### exit

> The process is quitting with a code.

``` lua
process:on('exit', function( code )
  p( code )
end )
```

### ['signal']

> Listen for a signal from the operating system.

``` lua
process:on('sigint', function()
  p( 'SIGINT' )
end )

process:on('sigterm', function()
  p( 'SIGTERM' )
end )
```

Signal | Description
------: | ----------
SIGINT | ??
SIGTRAP | ??
SIGUSR1 | ??
SIGUSR2 | ??
SIGTTOU | ??
SIGVTALRM | ??
SIGIO | ??
SIGPROF | ??
SIGPOLL | ??
SIGPIPE | ??
SIGQUIT | ??
SIGTERM | ??
SIGKILL | ??
SIGTSTP | ??
SIGHUP | ??
SIGXFSZ | ??
SIGXCPU | ??
SIGSEGV | ??
SIGCHLD | ??
SIGSTKFLT | ??
SIGSYS | ??
SIGALRM | ??
SIGPWR | ??
SIGURG | ??
SIGILL | ??
SIGBUS | ??
SIGFPE | ??
SIGWINCH | ??
SIGTTIN | ??
SIGIOT | ??
SIGABRT | ??
SIGCONT | ??

##Sockets

### data

> Incoming data on the socket.

``` lua
socket:on('data', function( chunk )
  p( chunk )
end )
```

### error

> An error has occurred on the socket.

``` lua
socket:on('error', function( err )
  p( err )
end )
```

### timeout

> Socket has timed out.

``` lua
socket:on('timeout', function( err )
  p( err )
end )
```

## close

> Socket has closed.

``` lua
socket:on('close', function()
  p( 'closed' )
end )
```

## TCP Server

### connection

> A client has connected to the server.

``` lua
server:on('connection', function( incoming_client )
  p( incoming_client )
end )
```

### error

> Server socket has an error.

``` lua
server:on('error', function( err )
  p( err )
end )
```

### close

> Server socket has closed.

``` lua
server:on('close', function()
  p( 'closed' )
end )
```