# AgPi - An interface for Tartarus and Raspberry Pi

## Getting Started
WiringPi is a C library which provides APIs to access the GPIO pins and other peripherals of Raspberry Pi. Thanks to the efforts of [Midhul Verma](https://github.com/webglider) and Nikhil Teja Alamanda, a WiringPi-Prolog wrapper was created as a part of the AgPi project. Through this wrapper, Tartarus agents can access the different peripherals of a Raspberry Pi and hence, transcended its predecessors. 
> WiringPi-Prolog wrapper source code is maintained [here](https://github.com/webglider/WiringPi-Prolog).

### Installing and loading the WiringPi-Prolog interface

1. Make sure the latest version of Raspbian OS (or any Debian based OS) is installed on Raspberry Pi. The OS can be downloaded from the following [link](https://www.raspberrypi.org/downloads/raspbian/).
2. Install SWI-Prolog on the Raspberry Pi OS (as root user) using the command:<br>```% sudo apt-get install swi-prolog```
3. Download/Copy the WiringPi-Prolog tar file ([click here](https://drive.google.com/open?id=0BwomYMAGUtKIMjg4RnNjajhCX28)) onto the Raspberry Pi.
4. Unzip the WiringPi-Prolog zip file using the command:<br>```$ unzip <file_name>```
5. Check the swi-prolog installation directory. Generally the location is ‘/usr/lib/swi-prolog’. To confirm, use the following commands on the terminal:
<br>```$ swipl```
<br>```?- file_search_path(swi, X).```
6. Copy the wipi folder from the unzipped folder (step 4) to the folder returned in step 5.
7. **Come out of the superuser (root) mode if still in it**. You can do this by closing all the terminals which are currently running and then starting a new terminal.
8. Go to your working directory (the folder where you will be working with your project files).
9. Copy the ‘platform_pi.pl’ ([provided here](https://drive.google.com/open?id=0BwomYMAGUtKILVdzSXpnbmhzQlE)) file in this directory.
10. Now start prolog with sudo permission (**very important**):
<br>```$ sudo swipl```
11. Consult the `platform_pi.pl` using:
<br>```?- consult('platform_pi.pl').``` 
      <br>This will load all of the Tartarus predicates.
12. Execute the command:
<br>```?- start_peripherals.```
       <br>This will start the Peripheral Interface. Make sure no errors occur during this step.
13. Now the peripheral interface is ready, and you can use WiringPi-Prolog predicates to control the GPIO pins.

### GPIO pin mapping for WiringPi
Below is the pin mapping between AgPi and Raspberry pins. The column **wPi** is the one which we use and its equivalent pin is under the column BCM. A physical hardware layout is also shown in the below figure.

![alt text](https://github.com/tushar-semwal/ProjectTartarus/blob/master/Images/gpio_readall1.png)


## AgPi built-in predicates
Since AgPi is a wrapper over WiringPi, the commands used in WiringPi are same as in AgPi but just comes with a flavor of Prolog. The predicates available with AgPi are:

### 1. [General Purpose Input Output](https://github.com/tushar-semwal/ProjectTartarus/wiki/General-Purpose-Input-Output)
### 2. [I2C interfacing](https://github.com/tushar-semwal/ProjectTartarus/wiki/I2C-interfacing)
### 3. [Timer predicates](https://github.com/tushar-semwal/ProjectTartarus/wiki/Timer-predicates)
### 4. [Pulse Width Modulation](https://github.com/tushar-semwal/ProjectTartarus/wiki/Pulse-Width-Modulation)