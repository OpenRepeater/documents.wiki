# System Requirements
In order to setup your preconfigured bootable SD card you will need the following:
* SD Card of 4GB or Greater
* Card Reader capable of reading larger SDHC cards
* The Disk Image
* An Imaging Application such as ApplePi-Baker (Mac) or Win32DiskImager (Windows)

# Install the IMG onto the SD Card
## Installing from Windows (Win32DiskImager)
1. Download and install the [Win32DiskImager](http://sourceforge.net/projects/win32diskimager) utility (if you haven't already).
1. Obtain the latest copy of the disk image for the project. This is a customized distribution based on the Raspbian OS with preinstalled packages and the base code configured for use on a Raspberry Pi, Model B.
1. Extract the image file from the downloaded .zip file, so you now have "distribution-name.img".
1. Insert the SD card into your SD card reader verify it's drive letter.
1. Run the Win32DiskImager. (Depending on your computer, you many need to right click and 'Run as Administrator')
1. Select the image file you extracted above.
1. Select the drive letter of the SD card in the device box. _WARNING: Make sure to select the correct drive! You could inadvertently damage your hard drive if you are not careful._
1. Click Write and wait for the write to complete.
1. Exit Win32DiskImager and eject the SD card.
1. Plug the card into your Raspberry Pi. You are now ready to boot.

## Installing from a Mac (ApplePi-Baker)
1. Download and install the [ApplePi-Baker](http://www.tweaking4all.com/hardware/raspberry-pi/macosx-apple-pi-baker/) application (if you haven't already).
1. Obtain the latest copy of the disk image for the project. This is a customized distribution based on the Raspbian OS with preinstalled packages and the base code configured for use on a Raspberry Pi, Model B.
1. Extract the image file from the downloaded .zip file, so you now have "distribution-name.img".
1. Insert the SD card into your SD card reader.
1. Run ApplePi-Baker.
1. Select the SD card under "PI-Crust : Possible SD-Cards". _WARNING: Make sure to select the correct drive! You could inadvertently damage your hard drive if you are not careful._
1. Under "Pi-Ingredients", select the image file you extracted above.
1. Click on the "IMG to SD-Card" button and wait for the write to complete.
1. Quit ApplePi-Baker and eject the SD card.
1. Plug the card into your Raspberry Pi. You are now ready to boot.

## Advanced Installation (Linux or Other Imaging Tools)
The directions above intended to be the most straight forward installation options to get the average user up and running as quickly as possible. There are a number of other GUI and command line utilities that you can uses if you are familiar with them. Use these at your own discretion. 

# Booting Up
The RPi is intended to run "headless" (meaning without a monitor and keyboard). If you want you can plug a monitor or TV in via the HDMI port to watch what is happen, otherwise you can SSH into the RPi.

1. Make sure that the SD Card that you prepared above is properly installed in the RPi
1. For the initial boot up, don't connect anything to the GPIO header at this time.
1. You may connect your network cable to the Ethernet port on the RPi. _See the section below about connecting to the network._
1. Connect a 5 VDC power adapter to the micro USB power connection. A power supply of at least 1 amp or greater is recommend.
1. You should see the status lights flashing on the RPi as it boots

# Connecting to the Network
With this custom built distribution, the Raspberry Pi's Ethernet port is pre-configured with a static IP address of 192.168.1.73. This network segment is the most common among routers. You will need to be able to connect to this IP address in order to access the web control panel and to be able to SSH into RPi. If your network is on the same 192.168.1.XXX segment and you don't have any thing on your network with the same IP address (192.168.1.73) then this process should pretty much be plug-and-play. If your network is setup differently then you will need to be able to setup a secondary network, or temporarily change the IP address of a computer to access the Pi and change it's network configuration to meet your needs. 

<!--
### My Network is setup as 192.168.1.XXX
....

### My Network is setup differently (Not 192.168.1.XXX)
....
-->
# Connect to the Web Control Panel
On a computer on the same network at the RPi, open a web browser and go to http://192.168.1.73/admin/. The default login is username: admin, password: raspberry. Once you are logged in, you can change the password in the upper right hand corner. 

# Starting SVXLink
SVXLink is not setup to start right out of the box for development purposes. You will need to SSH into the RPi at the default IP address (192.168.1.73) and log in with username: root, password: raspberry. There are two ways to start the server

### Starting SVXLink from the Command Line (with CLI feedback)
* Initialize the GPIO ports by running: "/var/www/svxlink gpio"
* Then type: svxlink
* To stop it, use CTRL + C

### Starting SVXLink as a deamon
* To start it type: "/var/www/svxlink start"
* To stop it, type: "/var/www/svxlink stop"

If you change any setting in the web interface, you will need to click on the link in the header of the page to rebuild the setting file, then you will need to stop SVXLink and restart it via SSH for the settings to take effect. Once everything is working as it should SVXLink will be setup in a future build to start as a deamon automatically and will be restarted by the web interface when a rebuild is initiated. 

# Note about Security
For development purposes, the system is pretty loose security wise: root access, simple passwords, etc. This is the responsibility of each developer to lock down to their liking. This will be locked down later when coming out of the beta testing phase. 