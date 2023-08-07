# Setting up audio
* I consider audio mission critical, as it allows for web conferencing and also listening to music as I work. 
* This may not be 100% accurate to the actual utility of [ALSA](https://github.com/alsa-project/alsa-utils) and [PulseAudio](https://www.freedesktop.org/wiki/Software/PulseAudio/). If you've got questions, check their sites. 
## Install alsa-utils
* `sudo apt-get install alsa-utils`
* ALSA ( Advanced Linux Sound Architecture ) is a system of modules that attaches to the kernel to allow sound to be played.
* This may already be installed by default on Kali Linux, but you should double check. 
## Install and set up PulseAudio
* PulseAudio is an audio control server put on top of the kernel layer (ALSA)
* `sudo apt-get install pulseaudio pulseaudio-*`
* This installs all the pulseaudio components including the modules for bluetooth.
## Install pavucontrol
* This is a GTK based audio controller. Eventually we'd like to move away from this and use a TUI solution, but it's got all the modern features of an audio control software, and will get you up and running pretty quickly 
## Installing bluetooth functionality
* Install Bluez
  * `sudo apt-get install bluez`
  * This is your basic bluetooth protocol stack, which Bluetuith depends upon.
* Install Bluetuith
  * `sudo go install https://github.com/darkhz/bluetuith`
  * [Bluetuith](https://github.com/darkhz/bluetuith) is a terminal user interface utility to scan, pair, and connect with bluetooth devices. 
#### Basic usage of Bluetuith
* Start Bluetuith
  * `sudo bluetuith`
* Scan for devices by hitting S on your keyboard. The list should populate
* Select a device you want to pair with using your arrow keys and hit P to pair.
* Select a paired device you want to connect with using your arrow keys and hit C to connect. 
* Use Pavucontrol or another program to switch inputs to your headphones
## Next steps 
* Integrate with keyboard keys through awesomewm's rc.lua 