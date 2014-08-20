### Compatibility

I've programmed and tested this firmware only on a original Arduino UNO R3 with an original Adafruit Motor Shield V2.
If you have problems with other Arduinos please let me know so i can add support for them.  
If you don't have problems let me also know and i will add it to this page.

### Preleminaries

I've written the code under Arduino IDE 1.0.5-r2.  
Maybe it will work on older releases but I have no knowledge of that.

You will need an [Adafruit Motor/Stepper/Servo Shield for Arduino v2 Kit](https://www.adafruit.com/product/1438) or at least a 100% compatible board (i don't know a clone of it) and the [AFMotor-Library](https://learn.adafruit.com/adafruit-motor-shield-v2-for-arduino/install-software)

### How to use

Solder your Shield  
Stack it on your Arduino  
Upload GCodeAFMotorV2  
For fine tuning please see [Settings](../Settings)

### Communication between [PC|Mac] and GCodeAFMotorV2

All communications happens over Serial.
You can send commands to GCodeAFMotorV2 with any Terminal-Software you want.  
On Windows (and maybe Linux with wine) you can also use my Software [hwCNC](https://github.com/hirnwunde/hwCNC).  
For detailed description waht can be sended to and what sended from GCodeAFMotorV2 please see [Communication](../Communication)