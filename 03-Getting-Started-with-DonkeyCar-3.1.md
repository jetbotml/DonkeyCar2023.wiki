## Open a terminal window enter the following command

### Create DonkeyCar App
This will create a folder called mycar with all the python code needed to drive the car.

`donkey createcar`

### Calibrate the front steering
[See WaveShare Calibrate](https://www.waveshare.com/wiki/DonkeyCar_for_Pi-Calibrate_DonkeyCar)

To make sure that the DonkeyCar can drive straight and make the needed turns around the track, the care hardware and software need to be calibrated. 

The front wheels should be straight forward and the servo wheel holder is aligned with the short pull bar at the top. Adjust the pull bars if needed.
![image](https://github.com/jetbotml/DonkeyCar2023/assets/66527036/ff1e4eea-1b23-4cf7-a8c6-a9483289c55c)

![image](https://github.com/jetbotml/DonkeyCar2023/assets/66527036/cf6ba717-80d0-43d8-a794-04cad01baebf)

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
