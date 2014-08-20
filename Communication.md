The entire communication between PC/Mac and GCodeAFMotorV2 goes over Serial.

### Terminal of your choice

You can use every program that can handle serial communication.  
For quick testing i had used the build-in "Serial monitor" of the Arduino-IDE.  
When i had more to do i had used PuttY.  
Whatever program you will use you have to setup the connection correct.  
Here are the required settigs:  
* Baudrate:   57600
* Paraty:     none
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
  
G00 & G01 are the same.  
To move your pencil/laser/cutter to a given position you only have to send:  
> G1 X20.30 Y2.65 F200;  

respectively  

> G0 X20.30 Y2.65 F200;  

You don't have to specify the Feedrate every time.  
When you dont give a feedrate with a command GCodeAFMotorV2 will use the last defined feedrate or if never was a feedrate was sended the default feedrate defined in the setup()-routine of the Main-Sketch.  

To move like a square: 
> G1 X10 Y0 F300;  
G1 X10 Y10;  
G1 X0 Y10;  
G1 X0 Y0;  

...  
to be continued
