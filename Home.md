Bifröst is an WS2811 LED strip controller for Arduino Nano.

## Description

Bifröst is an expansion board for the Arduino Nano v3.x for control of WS2811-based addressable RGB LED strips. Four LED outputs are provided for driving multiple strips; however, the RAM limitations of the ATmega328p must be kept in mind. A stereo audio jack and a socket for an Adafruit MAX4466 electret microphone are present for music visualization applications.

Four pushbuttons and three status LEDs onboard permit physical user control. If different peripherals are desired, an auxiliary connection header is provided for adding off-board I/O.

A socket for an HC-05 module is present, permitting serial communication and programming over Bluetooth. I2C connectors are provided for chaining multiple boards. A microSD card socket is also provided for storage of configuration settings, animations, etc.

## Errata

- __`ADC6` and `ADC7` cannot be used as digital pins on the Arduino Nano. Therefore, indicator LEDs `LED2` and `LED3` cannot be used.__
- __In order to not disable USB-serial programming when the HC-05 interface is enabled, short the RX solder jumper (JP3) using a 100 ohm resistor.__
- If a button input pin is used for high-speed output (e.g. driving additional LED strips), the 0.1 uF debounce capacitor on the button line must be removed.

# Licensing

This PCB design is released under the terms of the MIT License. The Ruddock House crest is copyright of Ruddock House, 2011-2020, and used with permission.