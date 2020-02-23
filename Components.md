## Arduino microcontroller
![](https://www.digibay.in/image/cache/data/se/465-a-arduino-uno-r3-atmega328-made-in-italy-190x190.jpg)

The Arduino is a general purpose self-contained microcontroller board with digital and analog input/output pins. These can be used to control and receive data from a variety of sensors, motors, and other electronic components. More info on the [official website](https://www.arduino.cc/en/Guide/HomePage) and [Wikipedia](https://en.wikipedia.org/wiki/Arduino_Uno).

The Arduino's native programming language is a modified (and slightly simplified) version of C/C++. Programs (called "sketches") can be loaded onto the board using the [Arduino IDE](https://www.arduino.cc/en/Main/Software). Extensive [libraries](https://www.arduino.cc/en/Reference/Libraries) allow the user to program a wide variety of components with simple commands.

The most popular version of the board is the Arduino Uno (pictured above). This can be purchased alone for as little as $10 on Amazon. A complete kit with the Uno and lots of components can be purchased for about $30 [here](https://amzn.to/2wz948Y). Note that we will be using the Arduino Mega board, which has a little more memory and more pins, but whose functionality is otherwise identical.

**Links**
- [Tutorial for beginners](https://www.tutorialspoint.com/arduino/index.htm)
- [Tutorials at Arduino.cc](https://www.arduino.cc/en/Tutorial/HomePage)

## HC-SR04 Ultrasonic Sensor
![](https://i2.wp.com/randomnerdtutorials.com/wp-content/uploads/2013/11/51tbSvuOcAL.jpg?resize=192%2C192&ssl=1)

This component sends and receives an audio signal. It has four pins labeled VCC, GND, TRIG, and ECHO. VCC and GND supply power. When the microcontroller sends a signal to the TRIG ("trigger") pin, an audio pulse is sent out. This bounces off an object and returns to the sensor, and the ECHO pin sends a signal back to the microcontroller. Using the time between the sent and received signals, the microcontroller determines the distance to the object.


**Links**
- [Tutorial (with sample code)](https://randomnerdtutorials.com/complete-guide-for-ultrasonic-sensor-hc-sr04/)
- [Datasheet](https://cdn.sparkfun.com/datasheets/Sensors/Proximity/HCSR04.pdf)

## MPU-9250
![](https://www.creatroninc.com/7615-home_default/mpu9250-9-dof-imu.jpg)

The MPU-9250 motion processing unit combines an accelerometer (for translational acceleration), a gyroscope (for angular velocity), and a magnetometer (a compass) in a very small package. Data from all three sensors can be combined to create very precise measurements of angular position (useful for determining when an object is turning). Although it has 9 pins, use of the [I2C protocol](https://learn.sparkfun.com/tutorials/i2c) means that we will only need to use four (two for power, two for communication).

**Links**
- [Tutorial](https://learn.sparkfun.com/tutorials/mpu-9250-hookup-guide?_ga=2.121584266.321024753.1582396097-2040971306.1582130732)
- [Datasheet](http://www.invensense.com/wp-content/uploads/2015/02/PS-MPU-9250A-01-v1.1.pdf)

## FS90R Servo Motor
![](http://www.importronic.net/Fotos/pololu_2820_peq.jpg)

This is a continuous servo motor that allows continuous 360-degree rotation with precise speed control. It has two power pins (voltage-in and ground) and one signal pin.

**Links**
- [General information](https://learn.sparkfun.com/tutorials/hobby-servo-tutorial/all)
- [Sample code](https://www.arduino.cc/en/Tutorial/Sweep) (note that this code is written for a regular 180-degree servo, but it still works unmodified for a continuous servo)