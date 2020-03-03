## Arduino IDE
Of course, code may be uploaded directly through the Arduino IDE with the Arduino Nano connected to a host computer through a serial port.. However, this is slow, and not ideal for remote applications.

## AVRDUDE
You can use AVRDUDE to directly flash the Arduino Nano with a `.hex` (binary) file with the Nano connected to a host computer. 
1. Using the Arduino IDE, generate the `.hex` file through `Export Compiled Binary` under the `Sketch` menu. You may also use `avr-gcc`, or Arduino CLI to obtain the binary.
   * Place the `.hex` file somewhere convenient. If generated using Arduino IDE, a pair of `.hex` files will appear in the sketch directory. Delete the `-with-bootloader` one, and use the other `standard` one.
2. A flash command with AVRDUDE, run in the same directory with the `.hex` file, would look like
```
avrdude -C /PATH/TO/AVRDUDE/CONFIGURATION/FILE -v -p atmega328p -c arduino -P PORT-b 115200 -D -V -U flash:w:C:filename.hex:i
```
where `PORT` is the serial port that the The `-V` flag is optional and instructs AVRDUDE to skip upload verification, shortening upload time.

## Bluetooth
If a HC-05 Bluetooth module is used for wireless programming, either of the above methods may be used. The serial port with which the Bluetooth module is associated must be selected in either method.

## Remote Applications
For more reliable wireless applications, a small computer (e.g. Raspberry Pi) may be connected to Bifröst, and the AVRDUDE command run remotely via SSH.