New chages to openrepeater

svxlink debian jessie pkgs
openrepeater debian pkgs
built openrepeater repo

Built a arm build server for debian pkgs for debian jessie

Building images for current arm devices:
odroid-c1
beagle bone black
raspi-2

Gui Fixes:
changed from mysql to sqlite for better performance on emmc/sd.
removed swap from gui as not used on arm devices
fixed gui to restart svxlink after writing out configurations.
added sudo user www-data and sudo scripts for start/stop/restart of svxlink
added phpLiteAdmin for managing the sqlite database tables

Changes to be worked on:
wwan/wan/lan/wlan/wlan-accesspoint gui configuration
fail2ban and monit configuration
gps location and clock setting
custom tones upload page (upload/read into db/set proper permissions)







