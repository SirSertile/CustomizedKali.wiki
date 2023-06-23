# Creating a bootable drive
Download the latest Kali Linux Netinstaller
Flash it to an appropriately sized flash drive with Rufus
# Installation
Power on the laptop and interrupt the startup. 

Select boot from USB.
# First steps on the command line
Log in 
Connect computer to Ethernet 
Run ~~sudo dhclient~~ to start the DHCP connection process
Hit a classic ~~sudo apt update~~ and ~~sudo apt upgrade~~
Install Kali Linux without the desktop environment. We will install this manually later. 
# Installing X11