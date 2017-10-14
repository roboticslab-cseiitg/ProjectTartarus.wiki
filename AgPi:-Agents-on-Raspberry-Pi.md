# AgPi - An interface for Tartarus and Raspberry Pi

## Getting Started
WiringPi is a C library which provides APIs to access the GPIO pins and other peripherals of Raspberry Pi. Thanks to the efforts of [Midhul Verma](https://github.com/webglider) and Nikhil Teja Alamanda, a WiringPi-Prolog wrapper was created as a part of the AgPi project. Through this wrapper, Tartarus agents can access the different peripherals of a Raspberry Pi and hence, transcended its predecessors. 
> WiringPi-Prolog wrapper source code is maintained [here](https://github.com/webglider/WiringPi-Prolog).

### Installing and loading the WiringPi-Prolog interface

1. Install the latest version of Raspbian on Raspberry Pi. The OS can be downloaded from the following [link](https://www.raspberrypi.org/downloads/raspbian/) .
2. Install swi-prolog on the system (as root user) using the command:<br>```% sudo apt-get install swi-prolog```
3. Download/Copy the WiringPi-Prolog tar file ([provided here](https://drive.google.com/open?id=0B5fn-iVXebaTOFFPUUNtdUxTdXM)) onto the Raspberry pi.
4. Unzip the WiringPi-Prolog zip file using the command:<br>```$ unzip <file_name>```
5. Check the swi-prolog installation directory. Generally the location is ‘/usr/lib/swi-prolog’. To check otherwise use the following commands:
<br>```$ swipl```
<br>```?- file_search_path(swi, X).			//returns installation directory.```
6. Copy the wipi folder from the unzipped folder(step 4) to the folder returned in step 5.
7. Get out of superuser if still in it.
8. Go to your working directory( the folder where you will be working with your project files).
9. Copy the ‘platform_pi.pl’ ([provided here](https://drive.google.com/open?id=0B5fn-iVXebaTR3hnYnpLc3RoRTQ)) file in this directory.
10. Now start prolog with sudo permission(very important):
<br>```$ sudo swipl```
11. Consult the `platform_pi.pl` using:
<br>```?- consult('platform_pi.pl').``` 
      <br>This will load all of the Tartarus predicates.
12. Execute the command:
<br>```?- start_peripherals.```
       <br>This will start the Peripheral Interface. Make sure no errors occur during this step.
13. Now the peripheral interface is ready, and you can use WiringPi Prolog predicates to control the GPIO pins.

## AgPi built-in predicates
Since AgPi is a wrapper over WiringPi, the commands used in WiringPi are same as in AgPi but just comes with a flavor of Prolog.

### General Purpose Input Output
> The arguments passed to a predicate can take three forms - Input, Output or Both, and are denoted by symbols +, - and ? respectively.

1. Set the mode of a pin to input or output using the `pinMode` command:
      <br>Syntax: `pinMode(+Pin,+Mode)`
      * Pin: GPIO pin number according to WiringPi.
      * Mode: INPUT (0) or OUTPUT (1) mode.
2. Use `digitalRead` command to read the input of a particular pin.
      <br>Syntax: `digitalRead(+Pin,-ValueReturned)`
      * Pin: GPIO pin number according to WiringPi.
      * ValueReturned: Returns a value - either HIGH (1) or LOW (0) for the pin.
3. Use `digitalWrite` command to write a value to the particular pin.
      <br>Syntax: `digitalWrite(+Pin,+Value)`
      * Pin: GPIO pin number according to WiringPi.
      * ValueReturned: set value HIGH (1) or LOW (0) for the pin.
<br><b>Example for LED:</b>
      1. Connect positive of led to GPIO pin 1(see WiringPi pin mapping) along with a resistance in series.
      2. Connect negative of led to GPIO pin 0(see WiringPi pin mapping).
      3. Write the following code to light up the LED:
            <br>```?- pinMode(0,0).```                --set pinmode of pin 0 to 0 for output.
            <br>```?- pinMode(1,0).```                --set pinmode of pin 1 to 0 for output.
            <br>```?- digitalWrite(0,0).```           --set value of pin 0 to 0 for LOW/ground.
            <br>```?- digitalWrite(1,1).```           --set value of pin 1 to 1 for HIGH/(3.3v).
      4. This will light up the LED.
      5. To turn it off use the command `digitalWrite(1,0)` to write value 0 to pin 1.


