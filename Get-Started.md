# Getting Started with Luvit

## Prebuilt Lit, Luvi, and Luvit

`https://luvit.io/install.html`

Place the __Lit__, __Luvi__, and __Luvit__ binaries in `/usr/local/bin`

## Install Luvit on a server

_This example is working with Ubuntu 14.04 on a [DigitalOcean](https://www.digitalocean.com/?refcode=cddeeddbbdb8) droplet._

Log in with your administration account.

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

## Set up app

``` bash
mkdir app
cd app
nano init.lua
```

Put the following in the init.lua file: `print "Hello"` and save the file.

## Run app

Browse to the folder holding your `app` folder.

``` bash
cd ..
luvit app
```

If everything worked you should see `Hello` printed out.

**_Great success, time to get coding!_**