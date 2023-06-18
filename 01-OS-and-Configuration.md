### Flash OS - Raspian Legacy (Buster)

* Follow Pi Wizard instruction to set location, keyboard, wifi, and get updates. 
* sudo apt-get update --allow-releaseinfo-change
* sudo apt-get upgrade

### Configure Pi

sudo raspi-config
* change default password for pi
* change hostname
* enable Interfacing Options - Camera
* enable Interfacing Options - SSH (optional)
* enable Interfacing Options - I2C
* select Advanced Options - Expand Filesystem so you can use your whole sd-card storage

### Additional Software

sudo apt install awscli -y

sudo apt install chromium-browser -y

sudo apt-get install zip unzip -y