## Sensors (Sub)



### Leak sensors x2

[[https://user-images.githubusercontent.com/25494253/219213610-bf42c4e1-61c1-45a5-b4b1-a181bb1c1a77.png | height=100px]]

https://core-electronics.com.au/grove-water-sensor-seeed-studio.html


### Power meter

[[https://user-images.githubusercontent.com/25494253/219214364-b324c113-e1fe-4750-8ed1-94ed746db706.png | height=100px]]

https://core-electronics.com.au/gravity-i2c-digital-wattmeter.html


### Inertial measurement unit

[[https://user-images.githubusercontent.com/25494253/219214571-c7db58f1-f2a1-4822-92f9-625f703e5d3f.png | height=100px]]

https://littlebirdelectronics.com.au/products/adafruit-9-dof-absolute-orientation-imu-fusion-breakout-bno055

### External depth/pressure sensor

[[https://user-images.githubusercontent.com/25494253/219215293-d200dea3-be98-4d1a-958f-a8d5a351b5f1.png | height=100px]]

https://bluerobotics.com/store/sensors-sonars-cameras/sensors/bar02-sensor-r1-rp/

### Air bag pressure sensor

[[https://user-images.githubusercontent.com/25494253/219213997-79fc8e1b-c1eb-4ae7-be8d-02885b939ad0.png | height=100px]]
[[https://user-images.githubusercontent.com/25494253/219156613-bffa37ea-1903-4fe1-8461-e54056ab150d.png | height=100px]]

https://core-electronics.com.au/adafruit-mprls-ported-pressure-sensor-breakout-0-to-25-psi.html

### Hall effect RPM sensor

[[https://user-images.githubusercontent.com/25494253/219215803-dcabdc60-4229-4ff6-8d0e-25ea03d491cc.png | height=200px]]

https://www.jaycar.com.au/ugn3503ua-hall-effect-sensor/p/ZD1902


## Sensors (External)

### Laser range finder

This system is currently being configured. The idea is that distance measurements taken above water, to a reflector attached to a rod protruding from the top of the sub, can be used to validate the on-board IMU accelerometer measurements. An infra red range finder, with a built in laser positioning red dot will be used to measure distance from end of test tank to sub. Each measurement will paired with a real time datetime stamp so that the distance data can be synchronized to the data collected on board the sub.

[[https://user-images.githubusercontent.com/25494253/219214877-8a77452f-62ec-4c79-aad7-7c82d3522877.png | height=100px]]

https://au.mouser.com/ProductDetail/DFRobot/SEN0366?qs=DPoM0jnrROUFbb4%2FJEBWmw%3D%3D

The range finder is connected to an ESP8266 D1 mini uC along with a real time clock:

[[https://user-images.githubusercontent.com/25494253/219488221-8fd6fc7d-bf29-43d4-aa6f-86f74fa89906.png | height=100px]]

https://core-electronics.com.au/adafruit-pcf8523-real-time-clock-assembled-breakout-board.html

Another ESP8266 D1 mini uC is connected to the remote laptop and using wifi + udp the range finder will send range/rtc data to remote software where it will be matched with data coming from the sub.


## Processing and Control

[Arduino (Bluno) Mega](https://core-electronics.com.au/bluno-mega-2560-a-bluetooth-4-0-micro-controller-compatible-with-arduino-mega.html)

[Arduino Leondardo](https://www.jaycar.com.au/duinotech-leonardo-tiny-atmega32u4-development-board/p/XC4431)

[RF Transceiver](https://www.dfrobot.com/product-57.html)

[SD card reader/writer](https://core-electronics.com.au/micro-sd-card-module-3-3-and-5v-compatible.html)

[real time clock](https://core-electronics.com.au/gravity-i2c-sd2405-rtc-module.html)

## Powering and Actuation

[motor drivers x2](https://core-electronics.com.au/makerverse-motor-driver-2-channel.html)

[push rod](https://core-electronics.com.au/6v-electric-push-rod-30mm-128n.html)
