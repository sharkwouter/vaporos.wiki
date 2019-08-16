It is possible to upgrade SteamOS to Vaporos. Doing this requires desktop mode to be enabled in Steam and the password of the desktop user to be set. Setting the password can be done by opening a terminal and using the ``passwd`` command.

To add the repo, open up a terminal in the desktop and use the following commands:
- ``wget http://download.vaporos.net/vaporos/pool/main/v/vaporos-archive-keyring/vaporos-archive-keyring_1.0_all.deb``
- ``dpkg -i vaporos-archive-keyring_1.0_all.deb``
- ``echo "deb http://download.vaporos.net/vaporos/ brewmaster main non-free contrib" | sudo tee -a /etc/apt/sources.list.d/vaporos.list``
- ``sudo apt-get update``
- ``sudo apt-get install vaporos-packages``

Now your system should be able to do all the same things as a fresh VaporOS installation.