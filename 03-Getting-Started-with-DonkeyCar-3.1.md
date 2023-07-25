## Open a terminal window enter the following command

### Create DonkeyCar App
This will create a folder called mycar with all the python code needed to drive the car.

`donkey createcar`

### Calibrate the front steering
[See WaveShare Calibrate](https://www.waveshare.com/wiki/DonkeyCar_for_Pi-Calibrate_DonkeyCar)

`cd ~/mycar`

`donkey calibrate --channel 0 --bus=1`

`nano config.py`

> ![image](https://github.com/jetbotml/DonkeyCar2023/assets/66527036/0f0d5dfe-9e5e-4c2b-aa85-30b908385bfc)


### Install Service of OLED Display

`cd ~`

`git clone https://github.com/waveshare/pi-display`

`cd pi-display`

`sudo ./install.sh`

`cd ~`
