# Initial Install
* Run `sudo apt-get install awesome xserver-xorg xinit xterm`
* The default config file is not in the user's directory, so we need to copy it 
* Copy rc.lua to .config/awesome
  * `mkdir $HOME/.config/awesome && cp /etc/xdg/awesome/rc.lua $HOME/.config/awesome/rc.lua`
# Install sublime text to configure rc.lua
* Download the 64 bit .deb file from [sublime text's site](https://www.sublimetext.com/download)
* `sudo dpkg -i (.deb file)` 