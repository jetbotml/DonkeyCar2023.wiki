### Flash OS - Raspian Legacy (Buster) Desktop

* Follow Pi Wizard instruction to set location, keyboard, wifi, and get update

* Menu / Preferences / Raspberry Pi Configuration/ Interfaces
> * enable Camera and I2C
> * Click OK and reboot

### **OR ** If Raspian Legacy (Buster) **lite**
    sudo apt-get update --allow-releaseinfo-change
    sudo apt-get upgrade
    sudo raspi-config
> * enable Interfacing Options - Camera
> * enable Interfacing Options - I2C
> * select Advanced Options - Expand Filesystem so you can use your whole sd-card storage
> * + setup location, keyboard, wifi

reboot

### Additional Software

    sudo apt install chromium-browser -y
    sudo apt-get install zip unzip -y
    sudo update-alternatives --install /usr/bin/python python $(which python2) 1
    sudo update-alternatives --install /usr/bin/python python $(which python3) 2
    sudo update-alternatives --config python


AWS

    sudo apt install awscli -y
    sudo pip3 install --upgrade awscli
    sudo pip3 install boto3

