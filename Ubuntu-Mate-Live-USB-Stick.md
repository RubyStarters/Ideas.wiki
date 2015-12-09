# Installation Log

* Download [Ubuntu Mate 15.10 64-bit PC ISO](https://ubuntu-mate.org/wily/) 
* Install ISO to USB-Stick using [Unetbootin](https://unetbootin.github.io/)
  * Max out `Space used to preserve Files on Reboots`. We will use this file system to install Ruby, Rails and other useful tools.
* Boot into the USB-Stick. Everything you are doing will be persisted, so that you only have to do it once.
* Enable the local firewall (in the console: `Applications`-`System Tools`-`Mate Terminal`)
  `sudo ufw enable`
* Set up your network connection
* Set your keyboard layout preferences in `System`-`Preferences`-`Hardware`-`Keyboard`-`Layouts`
* Update package information  
  `sudo apt-get update && sudo apt-get dist-upgrade`

* Install Chromium Browser
  `sudo apt-get install chromium-browser`

You can copy menu items from the start menu to the panel via _Right-Click_ on them and `Add this launucher to panel`