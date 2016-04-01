This is for developers looking for ways to modify the ownCloud snap by compiling a new version. This is not for people looking for ways to configure their existing ownCloud snap.

## Setup for Windows

### Creating the VM

1. Install VirtualBox
1. Download the AMD64 image: http://people.canonical.com/~mvo/all-snaps/amd64-all-snap.img.xz
1. Open "Command Prompt" and type `VBoxManage convertdd amd64-all-snap.img snappy.vdi --format VDI`
1. Create a virtual machine in VirtualBox using the newly created snappy.vdi as the hard drive
1. Create a NAT rule
	```
	SSH
	TCP
	Host IP: 127.0.0.1
	Host Port: 2222
	Guest IP: 10.0.2.15
	Guest Port: 22
	```

1. Start the VM
1. Login via shell using ubuntu/ubuntu
1. Update the distribution: `sudo snappy update`
1. Reboot: `sudo snappy reboot`

### Setting up the environment
1. Enable classic mode (apt tools, etc.): `$ sudo snappy enable-classic`
1. Switch to classic: `$ sudo snappy shell classic`
1. Install snapcraft, the tool used to build new snaps, git and go: `$ sudo apt-get install snapcraft git golang`
1. Install git: `$ sudo apt-get install git`
1. Install git: `$ sudo apt-get install git`

## Working on the ownCloud image

### Getting a working version

```
$ $mkdir snaps
$ git clone -b rolling https://github.com/kyrofa/owncloud-snap.git
$ cd owncloud-snap
$ snapcraft
```

It will take a few minutes to compile the snap

### Install your custom snap

Open another terminal
```
$ cd snaps/owncloud-snap
$ sudo snappy install owncloud_9.0.0_armhf.snap
```
