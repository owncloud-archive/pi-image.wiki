***please don't edit, a big change is WIP***

This is for developers looking for ways to modify the ownCloud snap by compiling a new version.

This is not for people looking for ways to configure their existing ownCloud snap.

## Setup for Windows

### Creating the VM

1. Install [VirtualBox](http://www.oracle.com/technetwork/server-storage/virtualbox/downloads/index.html)
1. Download the AMD64 image: http://people.canonical.com/~mvo/all-snaps/amd64-all-snap.img.xz
1. Open "Command Prompt" 
1. Convert the image to the VDI format using: `VBoxManage convertdd amd64-all-snap.img snappy.vdi --format VDI`
1. Grow the disk so that new snaps can be built: `VBoxManage modifyhd snappy.vdi --resize 8192`
1. Create a 8GB RAM, 4 core virtual machine in VirtualBox using the newly created snappy.vdi as the hard drive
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
1. Start a SSH session to 127.0.0.1:2222 and login using ubuntu/ubuntu
1. Resize the partition: `sudo resize2fs /dev/sda3 8G`
1. Update the distribution: `sudo snappy update`
1. Reboot: `sudo snappy reboot`

### Setting up the environment
1. Enable classic mode (apt tools, etc.): `$ sudo snappy enable-classic`
1. Switch to classic: `$ sudo snappy shell classic`
1. Install snapcraft, the tool used to build new snaps, git, go and ccache: `$ sudo apt-get install snapcraft git golang ccache`

## Working on the ownCloud image

### Getting a working version

```
$ mkdir snaps
$ git clone -b rolling https://github.com/kyrofa/owncloud-snap.git
$ cd owncloud-snap
$ snapcraft
```

It will take a few minutes to compile the snap

### Install your custom snap

Open another terminal
```
$ cd snaps/owncloud-snap
$ sudo snappy install owncloud_9.0.0ubuntu1_amd64.snap
```
