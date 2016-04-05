This is for developers looking for ways to modify the ownCloud snap by compiling a new version. This is not for people looking for ways to configure their existing ownCloud snap.

## Prerequisites

* [Having setup a development environment](https://github.com/owncloud/pi-image/wiki/Creating-a-Snappy-development-environment)
* [Having followed the basic tutorial](https://github.com/owncloud/pi-image/wiki/Building-your-first-snap)

## Working on the ownCloud image

On top of the basic knowledge required to build a snap, you will need to understand the following technologies

* Unix sockets and pipes
* Process forking
* GCC compilation (Makefile, flags, linking, etc.)
* Proxy
* PHP
* Apache
* SQL

### Getting a working version

Switch to classic mode and install git (remember [the bug mentioned in the tutorial](https://github.com/owncloud/pi-image/wiki/Building-your-first-image#step-1-get-snapcraft) if you get errors):

```
$ snappy shell classic
$ sudo apt-get install git
```

```
$ mkdir snaps
$ cd snaps
$ git clone -b master https://github.com/kyrofa/owncloud-snap.git
$ cd owncloud-snap
$ snapcraft
```

It will take a few minutes to compile the snap

### Sideload your custom snap

Open another terminal

```
$ cd snaps/owncloud-snap
$ sudo snappy install owncloud_9.0.0ubuntu1_amd64.snap
```