# Build Steps
- Download Kali Linux ARM image for Raspberry Pi
- Unzip with 7-zip and load to SD using [Win32DiskImager](http://sourceforge.net/projects/win32diskimager/)
- Install SD, boot up, log in as root/toor
- Connect to Wifi
- Re-key SSH:
```bash
rm /etc/ssh/ssh_host_*
dpkg-reconfigure openssh-server
service ssh restart
```
- Reset root password (```passwd```)
- Download and install TeamViewer:
```bash
wget http://download.teamviewer.com/download/linux/version_11x/teamviewer-host_armhf.deb
apt-get update
apt-get install libqt5gui5 libqt5qml5 libqt5quick5 libqt5webkit5 libqt5qml5 libqt5core5a qml-module-qtquick-controls qml-module-qtquick2 libqt5widgets5
apt-get -f install
dpkg -i teamviewer-host_armhf.deb
    #  then either:
    # teamviewer # start interactive session (GUI)
    # or:
    # sudo teamviewer setup # setup via CLI
```
- Installed raspi-config by running an [install script](https://raw.githubusercontent.com/snubbegbg/install_raspi-config/master/install.sh)
- Try again...
http://raspberrypi.stackexchange.com/questions/46520/expand-file-system-kali-linux-on-sd-card-of-16gb
- Install extra packages
http://www.goattack.com/2016/01/16/kali-linux-metapackages-getting-the-missing-tools-properly/