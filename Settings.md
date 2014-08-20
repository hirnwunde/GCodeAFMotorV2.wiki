## GCodeAFMotorV2.ino

### VERBOSE
Can be 0 to 4294967295 ( 16bit unsigned integer)  
Have to be 0 or 1  

If set to 1 GCodeAFMotorV2 will send some additional information. These are:  
* Start and End of a movement  
* X and/or Y for every step (not mm/in!)

### BAUD
Can be 0 to 4294967295 ( 16bit unsigned integer)  
Should be 300, 600, 1200, 2400, 4800, 9600, 14400, 19200, 28800, 31250, 38400, 57600 or 115200.  
If you use hwCNC it has to be 57600

### MAX_BUF
Can be 0 to 4294967295 ( 16bit unsigned integer)  
Should be untouched.  
Descripes the serial buffer size.  
Hardcoded in Arduino-Sources.  
If you need more the 64byte see [this Page](http://www.hobbytronics.co.uk/arduino-serial-buffer-size) for adjustments and please let me know what monstously commands you must send to GCodeAFMotorV2.

### STEPS_PER_TURN
Can be 0 to 4294967295 ( 16bit unsigned integer)  
Here you insert how many steps your stepper need for one full revolution (360°).  
Common values are:
* 100 for 3.6° per step
* 200 for 1.8° per step
* 400 for 0.9° per step

### MIN_STEP_DELAY
Can be 0 to 4294967295 ( 16bit unsigned integer)  
Should be untouched.  
Descripe the delay between every step of the motors in milliseconds.

### MAX_FEEDRATE
Can be 0 to 4294967295 ( 16bit unsigned integer)  
Should be >0


### MIN_FEEDRATE
Can be 0 to (MAX_FEEDRATE - 1)
If you use a laser minimal feedrate of 1 can be destructive.  

### StepsPerUnit
Can be 0 to 4294967295 ( 16bit unsigned integer)  
Insert here how many steps your Plotter-Setup need for one millimeter, decimeter, inch, foot, ℓP, astronomic unit or whatever unit of measurement you will use.  
See [Callibaration](Callibration) for information what you have to insert here  

### DimensionX
Can be 0 to 4294967295 ( 16bit unsigned integer)  
Descripes the traveling distance of your X-Axis

### DimensionY
Can be 0 to 4294967295 ( 16bit unsigned integer)  
Descripes the traveling distance of your Y-Axis

### SendPosAfterMove
Can be 0 to 4294967295 ( 16bit unsigned integer)  
Have to be 0 or 1  
Descripes whether sendPos() is called after each completed move (1) or not (0)

### SendPosWhileMove
Can be 0 to 4294967295 ( 16bit unsigned integer)  
Have to be 0 or 1  
Descripes whether sendPos() is called after each step of the motor (1) or not (0)

### hwCNC
Can be 0 to 4294967295 ( 16bit unsigned integer)  
Have to be 0 or 1  
Should GCodeAFMotorV2 process commands from hwCNC (1) or not (0)

### SendCommandBack
Can be 0 to 4294967295 ( 16bit unsigned integer)  
Have to be 0 or 1  
Send command back to console so you know the Arduino got the message

### HardwareEndSwitches
Can be 0 to 4294967295 ( 16bit unsigned integer)  
Have to be 0 or 1  
Did the plotter have limit end switches (1) or not (0)

### LimitSwitchHomeX, LimitSwitchHomeY, LimitSwitchEndX & LimitSwitchEndY
Can be 0 to 4294967295 ( 16bit unsigned integer)  
Descripes the Pin-Number of every switch.  
If my home switch for axis X is connected to pin 2 LimitSwitchHomeX should be 2.  
Same for the LimitSwitchHomeY, LimitSwitchEndX and LimitSwitchEndY  
