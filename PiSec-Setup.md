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
