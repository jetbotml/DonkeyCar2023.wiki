## Open a terminal window enter the following command

### Create DonkeyCar App
This will create a folder called mycar with all the python code needed to drive the car.

    donkey createcar


#### Calibration Safety

__Make sure your car is off the ground to prevent a runaway situation.__

Use a small box like the on the Raspberry Pi came in. 

![image](https://github.com/jetbotml/DonkeyCar2023/assets/66527036/5fc7ecda-5134-4856-8866-35c1668128aa)



### Calibrate the front steering
[See WaveShare Calibrate](https://www.waveshare.com/wiki/DonkeyCar_for_Pi-Calibrate_DonkeyCar)

#### Calibration Safety 
__Make sure your car is off the ground to prevent a runaway situation.__

Use a small box like the on the Raspberry Pi came in. 
![image](https://github.com/jetbotml/DonkeyCar2023/assets/66527036/5fc7ecda-5134-4856-8866-35c1668128aa)

To make sure that the DonkeyCar can drive straight and make the needed turns on the track, the car's hardware and software need to be calibrated. 

The front wheels should be straight forward.  Adjust the long pull bar if needed

![image](https://github.com/jetbotml/DonkeyCar2023/assets/66527036/ff1e4eea-1b23-4cf7-a8c6-a9483289c55c)

The servo wheel holder should be aligned with the short pull bar at the top. Adjust the short pull bar if needed.

![image](https://github.com/jetbotml/DonkeyCar2023/assets/66527036/cf6ba717-80d0-43d8-a794-04cad01baebf)

### Calibrate the servo software
Find the the left, center and right steering PWM for this car's servo.

The center should be half way between the left and right.  example:
> Left 200

> right 560

> center will be 380

To Do: In a terminal window enter the following

    cd ~/mycar
    donkey calibrate --channel 0 --bus=1

Try values 300, 400, 500 and see how the steering changes. Figure out the max turn for left and right. 

    #STEERING
    STEERING_CHANNEL = 0            #channel on the 9685 pwm board 0-15
    STEERING_LEFT_PWM = 230         #pwm value for full left steering
    STEERING_RIGHT_PWM = 440        #pwm value for full right steering

Once you have the numbers, edit the config.py and update the values you found. 

    nano config.py

The throttle should be set correctly as below

> ![image](https://github.com/jetbotml/DonkeyCar2023/assets/66527036/0f0d5dfe-9e5e-4c2b-aa85-30b908385bfc)



### Install OLED Display Service 

    cd ~
    git clone https://github.com/waveshare/pi-display
    cd pi-display
    sudo ./install.sh
    cd ~
