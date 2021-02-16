## Setting Up the Virtual Machine

#### [Download Xubuntu ISO](https://xubuntu.org/download/)

#### Install Oracle VM VirtualBox Manager

#### Create Virtual Machine on VirtualBox
1. Type: Linux, Version: Ubuntu (64-bit)
2. Memory size: 12,288 MB
3. Create a virtual hard disk now
4. VDI (VirtualBox Disk Image)
5. Fixed Size
6. 256 GB
7. Select created virtual machine > Settings > Storage
8. Under Storage Devices > Controller:IDE > Optical Drive: "IDE Secondary Master" > Click on the CD Icon
9. Browse for the downloaded ISO > OK
10. Turn on Virtual Machine

#### [Install Xubuntu](http://www.fixedbyvonnie.com/2015/07/how-to-setup-virtualbox-in-windows/)
1. "Install Xubuntu"
2. "Download updates while installing Xubuntu", leave "Install third-party software for..." unchecked
3. "Erase disk and install Xubuntu"
4. Enter credentials
5. Prompt to restart the "computer"
6. Prompt to press enter after removing medium - just press enter

#### [Set Up Xubuntu](http://www.fixedbyvonnie.com/2015/07/how-to-setup-xubuntu-linux-in-virtualbox-step-by-step/)
1. Login
2. VirtualBox Menu > Devices > "Insert Guest Additions CD Image"
3. Open Terminal Emulator
4. Type in `sudo apt-get install build-essential module-assistant`
5. `sudo m-a prepare`
6. `sudo /media/kndshein/VBox_GAs_6.1.16/VBoxLinuxAdditions.run` using appropriate username and file directory