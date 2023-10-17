# Creating a bootable drive
* Download the latest Kali Linux installer
  * You can use the minimal or full installer - up to you
* Flash it to an appropriately sized USB drive with Rufus
# THESE STEPS ARE OUTDATED
## What happened
* Base desktop installs include some dependencies that are hard to get. I was running into issues with dependency/sources.list, so I installed with GNOME
# Installation of base Kali with a desktop environment  
* Power on the laptop and interrupt the startup. 
* Select boot from USB and set the boot device to your bootable USB.
* Install Kali Linux with your preferred settings until you reach the Software Selection page. 
* Select the Large collection of tools.
# Installation of base Kali without a desktop environment 
* Power on the laptop and interrupt the startup. 
* Select boot from USB and set the boot device to your bootable USB.
* Install Kali Linux with your preferred settings until you reach the Software Selection page.
* Uncheck Desktop environment. 
* Select the Large collection of tools.
# First steps on the command line
* Log in 
* Connect your computer to Ethernet 
* Run ``sudo dhclient`` to start the DHCP connection process
* Run ``sudo apt update`` and ``sudo apt upgrade`` to update repositories and upgrade the installed packages
* Install NetworkManager 
  * ``sudo apt-get install NetworkManager``
# Installing LY 
* [LY](https://github.com/fairyglade/ly) is a login manager, which allows you to select a window manager on boot.
* Install dependencies to compile LY by running 
* `sudo apt install build-essential libpam0g-dev libxcb-xkb-dev`
* Follow the install instructions on the github for LY. 
* Note: As you currently do not have Xserver installed, if you login with xinitrc instead of shell, it will look for the nonexistent X directory and encounter an error. Make sure to boot with shell.
## Disabling LightDM
* LightDM is the base Kali Login Manager so you have to remove it. 