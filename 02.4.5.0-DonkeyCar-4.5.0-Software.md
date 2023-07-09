### Install Dependencies

`sudo apt-get install build-essential python3 python3-dev python3-pip python3-virtualenv python3-numpy python3-picamera python3-pandas python3-rpi.gpio i2c-tools avahi-utils joystick libopenjp2-7-dev libtiff5-dev gfortran libatlas-base-dev libopenblas-dev libhdf5-serial-dev libgeos-dev git ntp -y`

#### **Optional?**

`sudo apt-get install libilmbase-dev libopenexr-dev libgstreamer1.0-dev libjasper-dev libwebp-dev libatlas-base-dev libavcodec-dev libavformat-dev libswscale-dev libqtgui4 libqt4-test -y`

### Setup Virtual Environment

`python3 -m virtualenv -p python3 env --system-site-packages`

`echo "source ~/env/bin/activate" >> ~/.bashrc`

`source ~/.bashrc`

### Install DonkeyCar Python Code - WaveShare Branch for DonkeyCar Software 3.1.0

`mkdir projects`

`cd projects`

`git clone https://github.com/autorope/donkeycar`

`cd donkeycar`

`git checkout 4.5.0`

`pip install -e .[pi]`

`pip install https://github.com/lhelontra/tensorflow-on-arm/releases/download/v2.2.0/tensorflow-2.2.0-cp37-none-linux_armv7l.whl`

`pip install protobuf==3.20.*`

**Test tensorflow version - should show 2.2.0**

`python -c "import tensorflow; print(tensorflow.__version__)"`

#### Optional Install OpenCV

`sudo apt install python3-opencv -y`

`python -c "import cv2"`

### Create DonkeyCar App

`cd ~/projects/donkeycar`

`donkey createcar --path ~/mycar`