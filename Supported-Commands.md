# Supported Commands

## G-Commands  

### G00 & G01  
linear movement  
One coordinate mandatory. If X is given, Y is optional and vice versa.  
All following commands are valid:  
`G01 X10 Y10 F400`  
`G00 Y13 F250`  
`G1 X30 Y13`  
`G0 X0 Y0`  

### G04
pause  
Need integer (for seconds) as argument which  
`G04 2` paused the program for 2 seconds   
`G4 25` paused the program for 25 seconds  

### G28
do homing
Move X- and Y-Axes to its origin  
Only supported if "HardwareEndSwitches" is set to 1 and limit switches are installed.  

### G90
switch to absolute movement

### G91
switch to relative movement

### G92
set new position

### G999
Software-G28  

### M18
release Motors for moving axes by hand (to move from limit switches for example)  

### M100
Display help screen

### M114
Sends actual position and feedrate