# Initial Install
* Run `sudo apt-get install awesome xserver-xorg xinit xterm`
* The default config file is not in the user's directory, so we need to copy it 
* Copy rc.lua to .config/awesome
  * `mkdir $HOME/.config/awesome && cp /etc/xdg/awesome/rc.lua $HOME/.config/awesome/rc.lua`
# Install sublime text to configure rc.lua
* Download the 64 bit .deb file from [sublime text's site](https://www.sublimetext.com/download)
* `sudo dpkg -i (.deb file)` 
# Understanding your config file
## What is going on? 
* Hit your modifier key + s to get a quick help dialog
## Mod key? 
* Modifier key is set and is the key you press in combo with others to interact with the windows manager. 
## Can I use this without keybinds?
* Yes, but you're not as cool or efficient.
## Do I have to follow your keybinds? 
* Heck no! If you're familiar with a set of keybinds from another program, feel free to use those. I am used to my old config from herbstluftwm, so I use something similar. 
## My changes aren't showing up, even though I saved the rc.lua file?
* If you've saved the rc.lua file and it's the one you have in the .config/awesome directory, make sure to restart awesome for changes to be reflected
  * Default keybind is Mod4 + Shift + R 