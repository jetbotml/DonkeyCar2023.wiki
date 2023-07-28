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

Java 3.8.3 (run one at a time)

    sudo apt install build-essential libncurses5-dev libgdbm-dev libnss3-dev libssl-dev libreadline-dev libffi-dev -y
    wget https://www.python.org/ftp/python/3.8.3/Python-3.8.3.tgz
    tar -zxvf Python-3.8.3.tgz
    cd Python-3.8.3
    sudo ./configure --enable-optimizations
    sudo make -j 4
    sudo make altinstall

enable alternatives

    sudo update-alternatives --install /usr/bin/python python $(which python2) 1
    sudo update-alternatives --install /usr/bin/python python $(which python3) 2
    sudo update-alternatives --install /usr/bin/python python $(which python3.8) 3
    sudo update-alternatives --config python

Additional tools

    sudo apt install chromium-browser -y
    sudo apt-get install zip unzip -y

AWS CLI

    sudo apt install awscli -y
    sudo pip3 install --upgrade awscli
    sudo pip3 install boto3

