## Drive your car

After you've calibrated your car you can start driving it.

__Reminder - Make sure your car is off the ground to prevent a runaway situation.__

Use a something like the Raspberry Pi box. 

![image](https://github.com/jetbotml/DonkeyCar2023/assets/66527036/1318be55-2a40-4d23-919e-722e062ea0ab)

### Start your car

    cd ~/mycar
    python manage.py drive

This script will start the drive loop in your car which includes a part that is a web server for you to control your car. You can now control your car from a web browser at the URL: <your car's hostname.local>:8887

Open a browser and connect to the DonkeyCar Monitor at __localhost:8887__

NOTE: When the car is started, a folder created under /mycar/data called tub_#_date to store the data for the session. The data is gathered when the throttle is engaged. To gather a clean dataset, best practice is to stop the "python manage.py drive" using __Contole + C__ and restart to begin the training with a new /mycar/data/tub. 

# There are 2 drive options

## 1. Use the gamepad (recommended) 

After starting the car, open a web browser from the Raspberry Pi desktop while the car is connected to the monitor. 

![image](https://github.com/jetbotml/DonkeyCar2023/assets/66527036/9fad24cf-4d97-4969-bdde-b9f36b04af3d)

Select Gamepad and set the throttle to 50% to start practicing. Test turns and speed while the car is on the Pi box. 

![image](https://github.com/jetbotml/DonkeyCar2023/assets/66527036/39e4581c-0b24-4cd6-a136-9e122521f308)

When you are ready to drive on the track, disconnect the monitor, place the car on the track and start driving. Start slow until you are comfortable handling the car.


## 2. Use the web browser joystick

You will need to use a tablet or phone connected to the same wifi. After starting the car, use a tablet or phone to connect to the car's web server using the car's IP:8887. The car should display its IP if the OLED Display Service was enabled in a previous step. 

Select Joystick (the joystick control area is labeled __click/touch to use joystic__) Use the joystick area to drive the car with your finger.

![image](https://github.com/jetbotml/DonkeyCar2023/assets/66527036/b46ce6c5-7b64-4ae9-9934-0f9a038c7658)

When finished driving, stop the "python manage.py drive" using __Contole + C__. 

***

References

http://docs.donkeycar.com/guide/get_driving/

