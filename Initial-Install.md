# Creating a bootable drive
* Download the latest Kali Linux Netinstaller
* Flash it to an appropriately sized USB drive with Rufus
# Installation
* Power on the laptop and interrupt the startup. 
* Select boot from USB and set the boot device to your bootable USB.
* Install Kali Linux with your preferred settings until you reach the Software Selection page.
* Uncheck Desktop environment. 
* Select the Large collection of tools.
# First steps on the command line
* Log in 
* Connect computer to Ethernet 
* Run ``sudo dhclient`` to start the DHCP connection process
* Hit a classic ``sudo apt update`` and ``sudo apt upgrade``
