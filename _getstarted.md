# Getting Started with Luvit

## Install Luvit on a server

_This example is working with Ubuntu 14.04_

``` bash
apt-get update
apt-get install git make
git clone https://github.com/luvit/luvit.git
cd luvit
make
make install
```

**luvit** will be installed into `/usr/local/bin`

## Create a new user

``` bash
adduser luvin --shell /bin/bash
```

Log back in with the `luvin` user.

## Set up App

``` bash
mkdir app
cd app
nano init.lua
```

Put the following in the init.lua file: `return "Hello"`

## Run App