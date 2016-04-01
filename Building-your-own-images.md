This is for developers looking for ways to modify the ownCloud snap by compiling a new version. This is not for people looking for ways to configure their existing ownCloud snap.

## Setup

1. Download the AMD64 image: http://people.canonical.com/~mvo/all-snaps/amd64-all-snap.img.xz
2. Login via shell using ubuntu/ubuntu
3. Enable classic mode (apt tools, etc.): `$ snappy enable-classic`
4. Switch to classic: `$ snappy shell classic`
5. Install snapcraft, the tool used to build new snaps: `$ sudo apt-get install snapcraft`