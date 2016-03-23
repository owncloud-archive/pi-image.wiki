## Network

Once the device has booted, you should be able to reach ownCloud by typing `owncloud.local` in your browser. This generally works on Mac systems and Linux systems if avahi/bonjour is running. Windows supports it from Windows 10 onwards.  It also might not always work if you have more advanced network configuration at home or the office.

One way to locate the device is to use your router. Many list all connected devices. The mac address starts with `b8:27`.
On most OS, you can open a command/console window and type `arp -a`. That will show you a list of IP addresses and mac addresses, letting you easily identify the IP of your device.

## Shell access

You can connect to the device using SSH, the default login and password are: ubuntu 

`$ ssh ubuntu@owncloud.local`

## Directory structure

`/snaps/<snap name>/current`:

The read-only application.

`/var/lib/snaps/<snap name>/current`:

System data directory (writeable).

`$HOME/snaps/<snap name>/current`:

User data directory (writeable).

## Useful commands

occ is available via a special command

`$ sudo owncloud.occ`

Listing running services

`$ sudo snappy service status`

Restarting a service

`$ sudo service owncloud_<service>_<snap version> restart`

Example:

`$ sudo service owncloud_mysql_9.0.0ubuntu1 restart`

Currently available services:

* apache
* mysql
* mdns-publisher

## The logs

The ownCloud log is located here:

`/var/lib/snaps/owncloud.canonical/<snap version>/owncloud/data/owncloud.log`

Monitoring

`$ sudo tail -f /var/lib/snaps/owncloud.canonical/9.0.0ubuntu1/owncloud/data/owncloud.log`

