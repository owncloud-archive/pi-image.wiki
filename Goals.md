## Easy to use from the start

No configuration should be required to get the device running ownCloud to be ready for duty as soon as it's plugged in.
Ideally, it should be very easy to discover the device on the network or to get it to show a local FQDN or IP.
Admins could either create the initial account or be shown the credentials on screen.

## Configurable

As ownCloud can be used in a lot of different scenarios, users should be offered a way to tune their setup.
There is currently a debate as to how much flexibility should be offered to users when it comes to tuning the web server itself, but some config files for Apache and PHP will have to be made available to admins in order to be able to offer more features such as previews for media files.

Access to the files is currently provided via SSH and SFTP

## Keep the data outside of the OS

**Warning:** This is not implemented yet

The data folder, containing all the files, should be on its own partition and mounted by the OS. That way users never lose their data when changing OS.