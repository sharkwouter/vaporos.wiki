VaporOS is build with scripts found in this repo. Developing for it has currently only been tested on Debian based systems. This guide assumes that you are running Debian, Ubuntu or a modified SteamOS.

# Dependencies

To be able to build VaporOS, a couple of packages which are used by the build scripts will need to be installed first. This can be done with the following command:
```bash
sudo apt-get install debootstrap lftp rsync reprepro p7zip-full xorriso git
```

# How to Build

To build VaporOS run the following commands:

 - ``git clone https://github.com/sharkwouter/vaporos.git``
 - ``cd vaporos``
 - ``./add-packages.sh && /gen.sh``

The script will create an ISO file called ``vaporos-latest.iso``. The ``add-packages.sh`` script does use sudo to create the chroot environment it uses to download the packages required to build the ISO.