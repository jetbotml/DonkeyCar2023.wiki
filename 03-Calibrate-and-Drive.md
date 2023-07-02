**Select either**
* [WaveShare Calibrate](https://www.waveshare.com/wiki/DonkeyCar_for_Pi-Calibrate_DonkeyCar)

* cd ~/mycar
* donkey calibrate --channel 0 --bus=1
* nano config.py

`#STEERING`
`STEERING_CHANNEL = 0            #channel on the 9685 pwm board 0-15`
`STEERING_LEFT_PWM = 200         #pwm value for full left steering`
`STEERING_RIGHT_PWM = 560        #pwm value for full right steering`

`#THROTTLE`
`THROTTLE_CHANNEL = 0            #channel on the 9685 pwm board 0-15`
`THROTTLE_FORWARD_PWM = 4095     #pwm value for max forward throttle`
`THROTTLE_STOPPED_PWM = 0        #pwm value for no movement`
`THROTTLE_REVERSE_PWM = -4095    #pwm value for max reverse throttle`

**Or**

* [autorope DonkeyCar 4.5.0](https://github.com/jetbotml/DonkeyCar2023/wiki/02.4.5.0-DonkeyCar-4.5.0-Software)