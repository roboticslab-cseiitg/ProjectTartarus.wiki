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
7. Get out of superuser if still in it. You can do this by closing all the terminals which are currently running and then starting a new terminal.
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

## AgPi built-in predicates
Since AgPi is a wrapper over WiringPi, the commands used in WiringPi are same as in AgPi but just comes with a flavor of Prolog.

## GPIO pin mapping for WiringPi
Below is the pin mapping between AgPi and Raspberry pins. The column **wPi** is the one which we use and its equivalent pin is under the column BCM. A physical hardware layout is also shown in the below figure.
![alt text](https://github.com/tushar-semwal/ProjectTartarus/blob/master/Images/gpio_readall1.png)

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
      1. Connect positive of led to GPIO pin 1(see AgPi pin mapping) along with a resistance in series.
      2. Connect negative of led to GPIO pin 0(see AgPi pin mapping).
      3. Write the following code to light up the LED:
            <br>```?- pinMode(0,0).```                --set pinmode of pin 0 to 0 for output.
            <br>```?- pinMode(1,0).```                --set pinmode of pin 1 to 0 for output.
            <br>```?- digitalWrite(0,0).```           --set value of pin 0 to 0 for LOW/ground.
            <br>```?- digitalWrite(1,1).```           --set value of pin 1 to 1 for HIGH/(3.3v).
      4. This will light up the LED.
      5. To turn it off use the command `digitalWrite(1,0)` to write value 0 to pin 1.

# I2C
1. Connect the I2C device to the Raspberry Pi.
2. Check if the device is connected properly using the command:
<br>```$ sudo i2cdetect -y 1```
      <br> It should show something like:<br>
      ![alt text](https://github.com/tushar-semwal/ProjectTartarus/blob/master/Images/i2cdetect1.png)
3. The address of the I2C device that we interact with is the one that appears on the table in the above image.
4. The commands that can be used to interact with the I2C device are:
      * <b>`wiringPiI2CSetup(Addr,Fd)`:</b> To setup a connection with the device.
            <br>- Addr: The address of the device obtained in step 2. Example: 0x68 (refer image in step 2).
            <br>- Fd: The value returned by the setup command for furthur referencing to the device.
      * <b>`wiringPiI2CWriteReg8(Fd,Reg,Val)`:</b> To write a value in a particular register on the device.
            <br>- Fd: The value of Fd obtained from the setup command.
            <br>- Reg: Address of the register to which the value is to be written.
            <br>- Val: The value to be written to the particular register (reg).
            
      * <b>`wiringPiI2CReadReg8(Fd,Reg,Val)`:</b> To read the output from a particular register on the device.
            <br>- Fd: The value of Fd obtained from the setup command.
            <br>- Reg: Address of the register from which the value is to be read.
            <br>- Val: The value stored in the register returned by the command.

#### Note: `wiringPiI2CReadReg16(Fd,Reg,Val)` and `wiringPiI2CWriteReg16(Fd,reg,Val)` are also available.

<br><b>Example for IMU:</b>
      1. Follow the first three steps of I2C to connect the IMU to Raspberry pi.
      2. Now once we get the address we type the following commands:
      <br>```?- wiringPiI2CSetup(0x68, Fd).```                  --returns the value of Fd (4 in this case) to be used in later commands.
      <br>```?- wiringPiI2CWriteReg8(4,0x6b,0x00).```           --sets a value to particular registers (refer to IMU datasheet) to awaken the device.
      <br>```?- wiringPiI2CWriteReg8(4,0x6c,0x00).```           --sets a value to particular registers to awaken the device.
      <br>```?- wiringPiI2CWriteReg8(4,0x74,0x00).```           --sets a value to particular registers to awaken the device.
      <br>```?- wiringPiI2CReadReg8(4,0x43,T).```               --returns the value of stored in 0x43 register.

# Time based functions
The commands are mentioned below:
1. <b>delay(t):</b> Used to apply a delay of *t* milliseconds.
      * *t*: Time in milliseconds.
2. <b>delayMicroseconds(t):</b> Used to apply a delay of t microseconds.
      * *t*: Time in microseconds.
3. <b>millis(T):</b> It returns a number (T) representing the number of milliseconds since the program called one of the AgPi functions. It returns an unsigned 32-bit number which wraps after 49 days.
      * T: Time in milliseconds returned by the function.
4. <b>micros(T):</b> It returns a number representing the number of microseconds since the program called one of the AgPi functions. It returns an unsigned 32-bit number which wraps after approximately 71 minutes.
      * T: Time in microseconds returned by the function.

<br><b>Example for LED blinking:</b>
* Commect a LED to Raspberry Pi at GPIO pins 1 (HIGH) and 0 (LOW).
* Write the following code in a prolog file(in the working directory).
<br> [Blink_Led](https://github.com/krishnarohila/Tartarus-test/blob/master/blink_led.pl)
* Now start prolog with sudo permission(very important):
<br>```$ sudo swipl```
* Consult the `platform_pi.pl` using:
<br>```?- consult('platform_pi.pl').``` 
      <br>This will load all of the Tartarus predicates.
* Execute the command:
<br>```?- start_peripherals.```
* Execute the following command to see the LED blink and the output of millis command on terminal.
<br>```?- start.```
