Welcome to the DonkeyCar2023 wiki!

Reference

* http://docs.donkeycar.com/guide/robot_sbc/setup_raspberry_pi/
* https://www.waveshare.com/wiki/DonkeyCar_for_Pi-Setup_Raspberry_Pi

__NOTE__  
For this event, we are using DonkeyCar 3.1 from Waveshare's branch at https://github.com/waveshare/donkeycar

***

Deep Learning Autopilot: http://docs.donkeycar.com/guide/train_autopilot/

***
Event Steps

1. Assemble PiRacer: https://github.com/jetbotml/DonkeyCar2023/wiki/1-PiRacer-Assembly-Manual
> Key: Step 11. The front wheels should be straight forward. Adjust the long pull bar if needed
2. Getting Started with DonkeyCar 3.1: https://github.com/jetbotml/DonkeyCar2023/wiki/2-Getting-Started-with-DonkeyCar-3.1
> Key: Calibrate the front steering. The servo should be at the servo midpoint when the horn is attached and the center steering PWM must be half way between the left and right.
3. Start Driving: https://github.com/jetbotml/DonkeyCar2023/wiki/3-Start-Driving-and-Collect-Data
> Key: Good training data is important. Practice driving then stop the program, delete the data/tub_ folders and restart the manage.py drive with an empty data folder.  
4. Create Inference Model: https://github.com/jetbotml/DonkeyCar2023/wiki/4-Create-Inference-Model
5. Load Model and Drive Autonomously: https://github.com/jetbotml/DonkeyCar2023/wiki/5-Load-Model-and-Drive-Autonomously
6. Repeat 3, 4 & 5 on a new track 
