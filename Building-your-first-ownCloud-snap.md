This is for developers looking for ways to modify the ownCloud snap by compiling a new version. This is not for people looking for ways to configure their existing ownCloud snap.

The world of Snappy is a brave new world - a very different environment to work in for a package or image developer. To help make it easier to navigate the Snappy world, this article provides a basic introduction (and links to more) as well as a walk-through of the process of building a Snap and hacking a running one.

## The basics

Snappy Ubuntu Core provides a base OS on which applications (snaps) are mounted as read-only images. A snap can not depend on other snaps so each contains all it needs beyond the base OS and is completely isolated from it. That is, in simple terms: if you ssh into a system running an ownCloud snap (which comes with PHP, Apache and MariaDB), running the php command will return a 'command not found'! Neither could the ownCloud instance modify any of its own files, except those specifically put in a writable area. When upgrading, a new snap just replaces the old and hooks into the writable area of the old one. Upgrades are thus atomic and can be rolled back easily in case of problems. If you have multiple server snaps running, say one with ownCloud and one with Drupal, on one system, you will have two Apache's, two mysql's and so on. Ubuntu Snappy uses a variety of clever tricks to keep the overhead which that creates under control including automatic data de-duplication and memory sharing. Find on the Ubuntu website a [big picture overview of Snappy](https://developer.ubuntu.com/en/snappy/).

In the following, we'll go over building a new Snap.

## Creating a Snappy development environment

### Requirements

* 4GB RAM (more is better)
* Multi-core processor
* 8GB+ HD. You will need a minimum of 10GB of space to comfortably work on the ownCloud snap

### Windows

1. Install [VirtualBox](http://www.oracle.com/technetwork/server-storage/virtualbox/downloads/index.html)
1. Download the AMD64 image: http://people.canonical.com/~mvo/all-snaps/amd64-all-snap.img.xz
1. Open "Command Prompt" 
1. Convert the image to the VDI format using: `VBoxManage convertdd amd64-all-snap.img snappy.vdi --format VDI`
1. Grow the disk so that new snaps can be built: `VBoxManage modifyhd snappy.vdi --resize 10500`
1. Create a 8GB RAM, 4 core virtual machine in VirtualBox using the newly created snappy.vdi as the hard drive
1. Create a NAT rule
	```
	Name    Protocol     Host IP       Host Port    Guest IP      Guest Port
	SSH     TCP          127.0.0.1     2222         10.0.2.15     22
	```

1. Start the VM
1. Start a SSH session to 127.0.0.1:2222 and login using ubuntu/ubuntu: `ssh -p 2222 ubuntu@127.0.0.1'
1. Resize the partition: `sudo resize2fs /dev/sda3 10G`
1. Update the distribution: `sudo snappy update`
1. Reboot: `sudo snappy reboot`

### Linux

1. Install [VirtualBox](http://www.oracle.com/technetwork/server-storage/virtualbox/downloads/index.html)
1. Download the AMD64 image: http://people.canonical.com/~mvo/all-snaps/amd64-all-snap.img.xz
1. Open a terminal 
1. Convert the image to the VDI format using: `VBoxManage convertdd amd64-all-snap.img snappy.vdi --format VDI`
1. Grow the disk so that new snaps can be built: `VBoxManage modifyhd snappy.vdi --resize 10500`
1. Create a 8GB RAM, 4 core virtual machine in VirtualBox using the newly created snappy.vdi as the hard drive
1. Under Network -> portforwarding, create the following NAT rule:
	```
	Name    Protocol     Host IP       Host Port    Guest IP      Guest Port
	SSH     TCP          127.0.0.1     2222         10.0.2.15     22
	```

1. Start the VM
1. Start a SSH session to 127.0.0.1:2222 and login using ubuntu/ubuntu
1. Resize the partition: `sudo resize2fs /dev/sda3 10G`
1. Update the distribution: `sudo snappy update`
1. Reboot: `sudo snappy reboot`

### TODO

Write guide without using a VM

### Pi

1. Determine what the network address of your device is
1. Start a SSH session using the device's address and login using ubuntu/ubuntu

*Note: Due to the very limited amount of RAM available, you maybe not be able to compile bigger snaps such as the ownCloud snap*

## Building your own snap

Snaps are a great way to deploy and manage software, but you will need to be familiar with the following technologies:

* File system permissions
* Bash scripting
* Debian packaging
* Python and or Go
* Daemons 

So how does building a Snap work?

### Overview

It starts with creating a folder structure with the source you want to build and the `snapcraft.yaml` file. This file is a recipe which is used to generate the snap from the source and whatever else you want it to pull in. snapcraft will take care of as much of the background work like pulling in dependencies as possible. So 'anything' includes things like packages of course, but a snapcraft can take care of building from source just as well.

### Step 1: get snapcraft

*NOTE: There is a bug in Core right now which requires you to enter this command to make sudo work:*

```
sudo mount --bind /dev/pts /writable/classic/dev/pts
```

Enable the classic shell:

```
$ sudo snappy enable-classic
````



Then enter the classic shell:

```
$ snappy shell classic
```

Install snapcraft: 

```
$ sudo apt-get install snapcraft
```

#### Step 2: put the source app in

Create a project directory and source directory

```
$ mkdir awesome-app
$ cd awesome-app 
$ mkdir src
$ cd src
```

Create a new file `main.cpp` with this content:

```
#include <iostream>

int main()
{
	std::cout << "Hello, world!" << std::endl;
	return 0;
}
```

Note that all the white space in in front of the words in the file has to be tabs, not spaces. You have to change this if you copy-paste from here. For those new to Linux command line work: `vi` starts the famous text editor. `i` lets you now edit the file. `Esc` then `:wq` to write the file and quit vi, type `:q!` instead if you made a mistake and don't want to save any of the changes you made.

And now create a `Makefile` with this content:

```
all: foo

foo:
	@g++ main.cpp -o foo

install:
	@mkdir -p $(DESTDIR)/bin
	@cp foo $(DESTDIR)/bin/

clean:
	@rm foo
```

Here, too, make sure all whitespace in front of the `@` signs are tabs, not spaces.

### Step 2b: optionally, build it to test

Install g++ and make to see if you can build main.cpp yourself:

```
$ sudo apt-get install g++ make
```

Now build the C++ file:

```
$ make
```

This should build the main.cpp and you get a 'foo' file you can execute which will tell you "Hello, world!":

```
$ ls
Makefile  foo  main.cpp  src
$ ./foo
Hello, world!
```

### Step 3: set up the snap

Go to the initial build folder (parent of src); install golang and init a snap folder

```
$ cd ..
$ sudo apt-get install golang-go
$ snapcraft init
```

This has created a very basic skeleton. Let's edit the snapcraft.yaml file:

```
name: foo
version: 1
summary: foo
description: foo
apps:
	foo:
		command: foo

parts:
	foo:
		plugin: make
		source: src/
		build-packages:
		 - g++
```

This part you can copy-paste as-is: snapcraft.yaml files on't do well with tabs so you actually have to use spaces here!

The crucial section here is the parts section. It tells snapcraft there's one component to the snap `foo` which has to be build using the plugin `make` and can be found in the folder `src`; building will need `g++`. Note that this folder can have any name - you could've called it `foo` as well.

The 'apps' section will essentially export the 'foo' command outside of the snap to Ubuntu Core it will run on so users can execute it. It will run <strong>within</strong> the snap, though, isolated from everything else on the system.

You can comment out things like the icon but feel free to experiment!

NOTE: There seems to be a bug where the comments (sections preceded by a #) can't be behind uncommented stuff, so only on new lines. So remove the comments if you run into problems!

### Step 4: build the snap

#### Fetching the files

Each part is composed of one or more deb package, source archive, git clone,

```
$ snapcraft pull
```

This will have created a `parts/foo/src` folder where the source is now located, ready for building (in the form of a link. In case of source from, say, git, it will download it). If you get an error, remove the # signs with the comments in the snapcraft.yaml file.

#### Compiling each "part"

```
$ snapcraft build
```

This will have created a `parts/foo/install/foo` - the binary output of make.

#### Staging the parts

```
$ snapcraft stage
```

This will, if there are multiple parts, bring them into a common staging area. You will now have a `stage/foo`.

#### Stripping binaries

```
$ snapcraft strip
```

Will turn the staging area into a final directory ready to be snapped. It will have a new folder, `snap/meta` which includes metadata for the snap including icons and such.

#### Creating the snap

```
$ snapcraft snap
```

To create the final snap.

#### Making changes to a single part

You don't need to rebuild everything after having made changes to a part.
Simply run `snapcraft clean apache` and then `snapcraft` in order to build a new snap after having made changes to the apache part. `snapcraft` is smart enough to not rebuild parts which have been snapped already.

#### Quickest way to build a snap

You don't actually have to go through all these steps by hand: running `snapcraft` will execute all of them automatically.

*Note: You can target specific plugins by adding the plugin's name at the end of the command: `snapcraft stage apache`*

### Step 5: install the snap

Once done, you can exit the classic shell, go into the project folder and install the snap:

```
$ exit
$ cd awesome-app
$ sudo snappy install foo_1_armhf.snap
```

(this assumes you're building a snap on a raspberry pi - that's where the `_armhf` part comes from)
If you've uploaded your snap to the snap store, you can just run:

```
$ sudo snappy install foo
```

Now do a second login to your testing device - so make sure you're not in the `classic shell` we were using to create the snaps.

Just running foo.foo will work. Note that the first time, it creates the writable folders it needs, now and in the future and does that with the permissions of the user you first run it with. If you happen to use `sudo`, for example, the next run will also need root capabilities! You can delete `/home/ubuntu/snaps/foo.sideload` (it will name this folder in the error) and run the app again. Or run `sudo chown -R ubuntu:ubuntu /home/ubuntu/snaps` to give your user the correct rights, which is what you'll need to do if the very first app you ran was executed with sudo - making the folder for the snaps itself requiring root rights.

At this point, you've created and installed your first snap and the basic principles should be clear! Let's do one more 'advanced' thing before we wrap up.

If you now look in `/snaps/bin` you find the binary for your snap and you can execute it. This uses the ubuntu container launcher to run your binary and it contains environment variables you can modify, as (super) user.

### Adding extra files

```
	config:
		plugin: copy
		files:
			config1: config/1
			config2: config/2
```

Adding the above to your snapcraft.yaml will let you add arbitrary configuration files! Note that the first `config:` is arbitrary - you can name the sections however you want. The config files can be in the same folder as the yaml (in this case), or in a folder under it. On the right side, `config/1` tells snapcraft to put the file in that folder, relative to the root of the snap.

You might want to run `snapcraft clean` before building a new snap, of course. Note that after installing it, there will be two snaps in `/snaps/foo` and the symlink to the command in /snaps/bin will still be the old one.

Run `snapcraft help plugins` for a list of plugins and `snapcraft help make` to get info on a specific plugin and how to use it.

### 1:12:53

<h2>Time to get to work</h2>
Now you've learned the basics of the OS behind the ownCloud Pi Project:  Snappy Ubuntu Core. You can go in and modify your ownCloud; more importantly, you know how we make our snaps and how you could contribute to that! 

You can find the <a href="https://github.com/kyrofa/owncloud-snap">official Ubuntu ownCloud snap here</a>. If you've got changes you think will benefit ownCloud users on all platforms, that's where you make them. Meanwhile, specific optimizations for the ownCloud-on-Pi can go here and last but not least, we built images from the scripts <a href="https://github.com/owncloud/pi-image">in this repository</a>.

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

Go classic and install git (remember [the bug under step 1](https://github.com/owncloud/pi-image/wiki/Building-your-first-image#step-1-get-snapcraft) if you get errors):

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

Open another terminal or exit the classic environment

```
$ cd snaps/owncloud-snap
$ sudo snappy install owncloud_9.0.0ubuntu1_amd64.snap
```