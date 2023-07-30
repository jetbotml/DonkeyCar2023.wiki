## Drive your car

After you've calibrated your car you can start driving it.

__Reminder - Make sure your car is off the ground to prevent a runaway situation.__

Use a something like the Raspberry Pi box. 

![image](https://github.com/jetbotml/DonkeyCar2023/assets/66527036/b086c4f7-881f-45f1-83ca-51d6d277e8f8)

### Start your car

    cd ~/mycar
    python manage.py drive

This script will start the drive loop in your car which includes a part that is a web server for you to control your car. You can now control your car from a web browser at the URL: <your car's hostname.local>:8887

There are 2 drive options

1. Use the gamepad

Start the web browser while the car is connected to the monitor. 

![image](https://github.com/jetbotml/DonkeyCar2023/assets/66527036/9fad24cf-4d97-4969-bdde-b9f36b04af3d)

Select Gamepad and test turns and speed. May be best if the throttle is set to 50% to start practice driving. 



![image](https://github.com/jetbotml/DonkeyCar2023/assets/66527036/39e4581c-0b24-4cd6-a136-9e122521f308)



2. Use the web browser joystick

![image](https://github.com/jetbotml/DonkeyCar2023/assets/66527036/b46ce6c5-7b64-4ae9-9934-0f9a038c7658)



