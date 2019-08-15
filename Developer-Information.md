This page will explain how development of VaporOS is done. The most important thing to know is that this project works by downloading the latest SteamOS ISO, extracting it and putting it back together with the VaporOS packages added to it.

Join [our Discord](https://discord.gg/qynSaKY) if you have any questions after reading this page.

### Files and directories

Here is a list of files and directories in this project and what they do.

#### Scripts

Within the root of this repo there are 3 script files:

- gen.sh
- add-packages.sh
- create-chroot.sh

After cloning this repo, the first out of these scripts which will be run is the add-packages.sh script. This script downloads all packages needed for the project. It gets these from the default.preseed and base_include files in the additions directory and a variable in the script. It creates a packages directory to put the packages in. It uses sudo to create a chroot to be able to download all dependencies

Out of these, gen.sh is the most important one. It builds the complete ISO. It used packages from the packages directory to do so! It transfers the content of the additions directory to the ISO it builds, overwriting files, more on that later.

The create-chroot.sh can be used for testing if all the packages in the .disk/base_include file install correctly. It creates a chroot environment from the buildroot directory of the ISO which was last generated. This fails if one of the packages from the .disk/base_include file fails to install. The chroot this script generates can also be used for other purposes. The add-packages.sh script also uses this script as well for creating the chroot it uses to download packages with.

#### The additions directory

The content of the additions directory will be copied on the ISO which gen.sh builds. It contains the bootloader configuration for the ISO and the following configuration files:

- default.preseed
- .disk/base_include (press ctrl+h in nautilus to be able to see this directory)

The default.preseed facilitates the automated installation. It also adds some packages to the system in the pkgsel line (just search for that in the file).

The base_include file contains a list of packages which will be installed in the first step of the installation process. This step is really bad at dependency resolution, so a lot of packages are installed later by the default.preseed file. Testing if the packages in this file install correctly can be done with the create-chroot.sh script.

#### Other files

The firmware.txt file contains which firmware files should be loaded when the ISO is booted.

The vaporos-archive-keyring.gpg file contains the public key of the VaporOS repository. Chroots created with create-chroot.sh have access to it.

The deb-multimedia-keyring.gpg file contains the public key of the Deb Multimedia repository. Chroots created with create-chroot.sh have access to it.

The isohdpfx.bin file is used for generating the iso. You need it, otherwise the ISO might not boot.

#### VaporOS specific packages

All the VaporOS specific packages can be found either [in this github repo](https://github.com/sharkwouter/vaporos-repository) or [in the VaporOS repository](http://download.vaporos.net/vaporos/).

Here is a list of packages which have been specifically created for VaporOS (which may be outdated at this point):
- **vaporos-repo**: This package adds the VaporOS repository by adding vaporos.list to /etc/apt/sources.list.d/
- **vaporos-archive-keyring**: This package adds the public key for the VaporOS repository to the system. Without it package installation will fail, which is why vaporos-repo depends on this package
- **vaporos-autoupdate**: Makes the SteamOS autoupdater also update packages from the VaporOS repository
- **vaporos-ftpserver**: An FTP server with a simple interface which shows instructions on screen on how to reach it. It generates a random password each time it is launched and only allows access to the home directory of the current user. The source code for it can be found [here on Github]()
- **vaporos-packages**: This package doesn't contain anything, but it does have all VaporOS specific packages listed as dependencies. This allows us to add new packages to VaporOS later without forcing users to reinstall or tinker with the command line to get the new packages. It also makes it possible for SteamOS users to upgrade their system to VaporOS easily.

## Adding New Packages

Adding a new package can be a bit strange