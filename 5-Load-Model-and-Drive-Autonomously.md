## Start your car with the model (YourModelFileName.h5)

    cd ~/mycar
    python manage.py drive --model ~/mycar/models/YourModelFileName.h5


## **Reminder** Start the car with the wheels off the ground

![image](https://github.com/jetbotml/DonkeyCar2023/assets/66527036/f35a4cfd-1e65-4967-ae75-79f748356d58)


## For autonomous driving or steering, use the web browser joystick on another device.

You will need to use a tablet or phone connected to the same wifi. After starting the car, use a tablet or phone to connect to the car's web server using the car's IP:8887. The car should display its IP if the OLED Display Service was enabled in a previous step. 

### Autonomous Driving

NOTE: As soon as **Local Pilot** is selected the car will start autonomous driving

* **Control Mode:** Select **Joystick ** (the joystick control area is labeled __click/touch to use joystic__) 
* **Max Throttle:** Set the Max throttle to about 50% to keep the car from going too fast
* **Mode & Pilot:** Select Local Pilot (Local Pilot is autonomous) 

![image](https://github.com/jetbotml/DonkeyCar2023/assets/66527036/ba8e03aa-549f-4b50-9ee1-e9549d0ab51b)

### Autonomous Steering

* **Control Mode:** Select **Joystick ** (the joystick control area is labeled __click/touch to use joystic__) 
* **Max Throttle:** Set the Max throttle to about 50% to keep the car from going too fast
* **Mode & Pilot:** Select Local Angle (Local Angle is the car steering while you provide the throttle) 

![image](https://github.com/jetbotml/DonkeyCar2023/assets/66527036/e3c6ba30-d755-4a56-8320-75d77692356d)

### Faster autonomous model?  

Use your working autonomous driving model to gather new data at a faster speed. Use Local Angle so the car steers while you provide faster throttle. 