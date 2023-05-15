# Programming
The onboard EEPROM can be programmed using the built in Arduino programmer. You can do so manually using a serial console or you can use the python programming interface(Not Finished).
<br /><br />
**Before programming the EEPROM make sure that all the DIP switches connecting to the z80 are OFF, and that all the DIP switches connecting to the Arduino are ON. Also switch the CE switch OFF and switch the WE switch ON(When writing to the EEPROM)** 
<br /><br />
## Using A Serial Console
You can manually program the EEPROM by sending the necessary commands to the Arduino through a serial console. This does require a serial console that supports sending hex.
### Software

These are some serial consoles that support sending hex. The Serial Monitor from the Arduino IDE does not have this feature so it does not work.<br />

* **Linux**
  * moserial
* **Windows**
  * *TODO*
* **MacOS**
  * *TODO*

### Connecting

**Using moserial** <br />
Use the 'Port Setup' button to set the baud rate to 115200 and set the device to `/dev/ttyUSB0` or `/dev/ttyACM0` (for Linux), if that doesn't work check if the Arduino is on another port. <br />
Now connect to the Arduino using the 'Connect' button, if the connection was successful you should see 'OPEN' in the bottom left corner of the moserial window. <br />
You can send commands to the Arduino by changing the 'ASCII' setting next to the Send button to 'HEX' and typing your command into the '*Outgoing*' text field.

### Commands

Once you have connected to the Arduino you can start sending commands to it.

* **Reading**
  * To print the first 256 bytes of the EEPROM you must send 'R' in ASCII, which is `52` in HEX
* **Writing**
  * To write a single byte into the EEPROM you must first initiate a write by sending 'w' in ASCII, which is `77` in HEX
  * Then you must send the address for the byte to be written at by sending 'A' + the 2 byte address, which is `41` + `0000`-`FFFF` in HEX
  * Now you have to send the byte that will be written at the address, by sending 'D' + the byte, which is `44` + `00`-`FF` in HEX
  * Now to finally write the byte you must send 'W', which is `57` in HEX

## Using The Programmer Interface
The easy way to program the EEPROM is by using the python programmer interface to upload a binary file.
### Installing
* **Prerequisites**
  * Python 3.9+
  * wxPython 3.0+
  * pyserial

Download the Programmer Interface from the repository, and run `python3.9 ProgrammerUI.py` for the GUI version.
It should look something like this:<br />
![Programmer Interface Screenshot](https://github.com/tristanvandeweg/z80/blob/master/img/pyprogui.png)

### Connecting
To connect to the Arduino click on the 'Settings' button, a menu like this should pop up:<br />
![Settings Menu Screenshot](https://github.com/tristanvandeweg/z80/blob/master/img/pyprogui_settings.png)<br />
The baud rate should be set to 115200 and the port is either `/dev/ttyUSB0` or `/dev/ttyACM0` (for Linux), you can then click the 'Connect to serial port' button and it the connection was successful the window should automatically close.

### Commands
* **Writing**
  * To write to the EEPROM select the binary file that you want to upload using the 'Select File' button
  * Click the 'Write' button to write the binary file to the EEPROM
* **Reading**
  * To read from the EEPROM click the 'READ' button and ~1-2 seconds later a window showing the contents should show up.<br />
![Output Screenshot](https://github.com/tristanvandeweg/z80/blob/master/img/pyprogui_readout.png)


### Troubleshooting
* **Programmer keeps 'waiting for z80 to enter high-impedance state'** <br />
Check if the z80 clock is set to the 1MHz oscillator or the adjustable 555 clock with a reasonable clock speed. If the clock is really slow or set to the manual button the z80 won't allow the USB programmer access to the data, address and control busses, causing it to wait forever/really long.