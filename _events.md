:construction: 

#Process

## error

> An error has occurred on the process.

``` lua
process.on('error', function( err )
  p( err )
end )
```

## exit

> The process is quitting with a code.

``` lua
process.on('exit', function( code )
  p( code )
end )
```

## [signal]

> Listen for an OS signal.

``` lua
process.on('SIGINT', function()
  p( 'SIGTERM' )
end )

process.on('SIGTERM', function()
  p( 'SIGTERM' )
end )
```

#Sockets
