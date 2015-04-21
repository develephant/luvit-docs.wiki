:construction: 

#Process

## error

> An error has occurred on the process.

``` lua
process:on('error', function( err )
  p( err )
end )
```

## exit

> The process is quitting with a code.

``` lua
process:on('exit', function( code )
  p( code )
end )
```

## [signal]

> Listen for an OS signal.

``` lua
process:on('sigint', function()
  p( 'SIGTERM' )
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

#Sockets
