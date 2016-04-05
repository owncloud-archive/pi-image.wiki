**BETA instructions**

1. Log in via SSH
1. Go into classic mode to be able to download the new snap
	```
$ sudo snappy deactivate owncloud
$ sudo snappy enable-classic
$ snappy shell classic
	```

1. Fetch the new package. In this example, we're downloading the snap linked to PR [owncloud-snap/#32](https://github.com/kyrofa/owncloud-snap/pull/32)
	```
$ wget https://code.launchpad.net/~olivier-interfasys/+snap/owncloud-snap/+build/515/+files/owncloud_9.0.0ubuntu1_armhf.snap
	```
1. Exit classic mode and install the new snap
	```
$ exit
$ sudo snappy install owncloud_9.0.0ubuntu1_armhf.snap
	```

1. Open your browser and go to the device's default web page
1. Create your admin account
1. Sync a large folder with the device
1. Report back in the PR
