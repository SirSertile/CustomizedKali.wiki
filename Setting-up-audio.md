# Setting up audio
* I consider audio mission critical, as it allows for web conferencing etc 
## Install alsa-utils
* `sudo apt-get install alsa-utils`
* This may already be installed by default on Kali Linux, but you should double check 
## Install and set up PulseAudio
* PulseAudio is an audio control server 
## Install pavucontrol
* This is a GTK based audio controller. Eventually we'd like to move away from this and use a TUI solution, but it's got all the modern features of an audio control software, and will get you up and running pretty quickly 
## Next steps 
* Integrate with keyboard keys through awesomewm's rc.lua 