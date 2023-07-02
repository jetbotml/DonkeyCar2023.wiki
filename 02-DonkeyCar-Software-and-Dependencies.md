### Install Dependencies

`sudo apt-get install build-essential python3 python3-dev python3-pip python3-virtualenv python3-numpy python3-picamera python3-pandas python3-rpi.gpio i2c-tools avahi-utils joystick libopenjp2-7-dev libtiff5-dev gfortran libatlas-base-dev libopenblas-dev libhdf5-serial-dev libgeos-dev git ntp -y`

`sudo apt-get install libilmbase-dev libopenexr-dev libgstreamer1.0-dev libjasper-dev libwebp-dev libatlas-base-dev libavcodec-dev libavformat-dev libswscale-dev libqtgui4 libqt4-test -y`

### Setup Virtual Environment

`python3 -m virtualenv -p python3 env --system-site-packages`

`echo "source ~/env/bin/activate" >> ~/.bashrc`

`source ~/.bashrc`

### Install DonkeyCar Python Code

**Select either**
* [WaveShare DonkeyCar 3.1.0](https://github.com/jetbotml/DonkeyCar2023/wiki/02.3.1.0-WaveShare-Branch-for-DonkeyCar-Software)

**Or**

* [autorope DonkeyCar 4.5.0](https://github.com/jetbotml/DonkeyCar2023/wiki/02.4.5.0-DonkeyCar-4.5.0-Software)

### Install OpenCV

`sudo apt install python3-opencv -y`

`python -c "import cv2"`

### Create DonkeyCar App

`donkey createcar --path ~/mycar`