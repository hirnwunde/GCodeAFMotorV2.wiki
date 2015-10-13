The entire communication between PC/Mac and GCodeAFMotorV2 goes over Serial.

### Terminal of your choice

You can use every program that can handle serial communication.  
For quick testing i had used the build-in "Serial monitor" of the Arduino-IDE.  
When i had more to do i had used PuttY.  
Whatever program you will use you have to setup the connection correct.  
Here are the required settings:  
* Baudrate:   57600
* Parity:     none
* StopBits:   One
* Databits:   8
* Buffersize: 64
If you have the option enable RTS and DTR.

Now you can connect to Arduino's virtual Com-Port and will be welcomed by GCodeAFMotorV2 (at least on the UNO. The Leonardo's SerialPort seems to work different)
> GcodeAFMotorV2Version 3-rc1  
> Commands:  
> G00 [X(steps)] [Y(steps)] [F(feedrate)]; - linear move  
> G01 [X(steps)] [Y(steps)] [F(feedrate)]; - linear move  
> G04 P[seconds]; - delay  
> G28; - move to Home-Position/Origin  
> G90; - absolute mode  
> G91; - relative mode  
> G92 [X(steps)] [Y(steps)]; - change logical position  
> M18; - release motors  
> M100; - this help message  
> M114; - report position and feedrate  
  
And here you will see all commands available to you.  
  
For a list what commands you can send and the meaning of commands see [Supported Commands](Supported Commands)
