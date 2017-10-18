> The arguments passed to a predicate can take three forms - Input, Output or Both, and are denoted by symbols +, - and ? respect

1. Connect the I2C device to the Raspberry Pi.
2. Check if the device is connected properly using the command:
<br>```$ sudo i2cdetect -y 1```
      <br> It should show something like:<br>
      ![alt text](https://github.com/tushar-semwal/ProjectTartarus/blob/master/Images/i2cdetect1.png)
3. The address of the I2C device that we interact with is the one that appears on the table in the above image.
4. The commands that can be used to interact with the I2C device are:
      * <b>`wiringPiI2CSetup(+Addr,-Fd)`:</b> To setup a connection with the device.
            <br>- Addr: The address of the device obtained in step 2. Example: 0x68 (refer image in step 2).
            <br>- Fd: The value returned by the setup command for furthur referencing to the device.
      * <b>`wiringPiI2CWriteReg8(+Fd,+Reg,+Val)`:</b> To write a value in a particular register on the device.
            <br>- Fd: The value of Fd obtained from the setup command.
            <br>- Reg: Address of the register to which the value is to be written.
            <br>- Val: The value to be written to the particular register (reg).
            
      * <b>`wiringPiI2CReadReg8(+Fd,+Reg,-Val)`:</b> To read the output from a particular register on the device.
            <br>- Fd: The value of Fd obtained from the setup command.
            <br>- Reg: Address of the register from which the value is to be read.
            <br>- Val: The value stored in the register returned by the command.

#### Note: `wiringPiI2CReadReg16(+Fd,+Reg,-Val)` and `wiringPiI2CWriteReg16(+Fd,+Reg,+Val)` are also available.

<br><b>Example for IMU:</b>
      1. Follow the first three steps of I2C to connect the IMU to Raspberry pi.
      2. Now once we get the address we type the following commands:
      <br>```?- wiringPiI2CSetup(0x68, Fd).```                  --returns the value of Fd (4 in this case) to be used in later commands.
      <br>```?- wiringPiI2CWriteReg8(4,0x6b,0x00).```           --sets a value to particular registers (refer to IMU datasheet) to awaken the device.
      <br>```?- wiringPiI2CWriteReg8(4,0x6c,0x00).```           --sets a value to particular registers to awaken the device.
      <br>```?- wiringPiI2CWriteReg8(4,0x74,0x00).```           --sets a value to particular registers to awaken the device.
      <br>```?- wiringPiI2CReadReg8(4,0x43,T).```               --returns the value of stored in 0x43 register.
