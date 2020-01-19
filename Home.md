Bifrost is an WS2811 LED strip controller for Arduino Nano.

# Description

Bifrost is an expansion board for the Arduino Nano v3.x for control of WS2811-based addressable RGB LED strips. Four LED outputs are provided for driving multiple strips; however, the RAM limitations of the ATmega328p must be kept in mind. A stereo audio jack and a socket for an Adafruit MAX4466 electret microphone are present for music visualization applications.

Four pushbuttons and three status LEDs onboard permit physical user control. If different peripherals are desired, an auxiliary connection header is provided for adding off-board I/O.

A socket for an HC-05 module is present, permitting serial communication and programming over Bluetooth. I2C connectors are provided for chaining multiple boards. A microSD card socket is also provided for storage of configuration settings, animations, etc.

# Connector map

| Reference | Function | Description |
|---|---|---|
| J1 | VIN | External power input screw terminal block. Connected to Arduino VIN. |
| J2 | VLED | External LED power input screw terminal block |

# Pin map

| Arduino Pin | Function | Description |
|---|---|---|
| RESET | RESET | HC-05 programming reset. Connect to HC-05 through JP2 |
| D0 | UART RX | UART receive. Connect to HC-05 through JP3 |
| D1 | UART TX | UART transmit. Connect to HC-05 through JP4 |
| D2 | BTN1 | SW1 input, with external pullup, debounce capacitor |
| D3 | BTN2 | SW2 input, with external pullup, debounce capacitor |
| D4 | BTN3 | SW3 input, with external pullup, debounce capacitor |
| D5 | LED1 | Output 1, with termination resistor |
| D6 | LED2 | Output 2, with termination resistor |
| D7 | LED3 | Output 3, with termination resistor |
| D8 | LED4 | Output 4, with termination resistor |
| D9 | BTN4 | SW4 input, external pullup, debounce capacitor |
| D10 | ~CS | SPI chip select, connected to SD card through 74LVC125 |
| D11 | MOSI | SPI MOSI, connected to SD card through 74LVC125 |
| D12 | MISO | SPI MISO, connected to SD card |
| D13 | LED_BUILTIN | Arduino builtin LED |
| A0 | AUD_L | Stereo audio input, left |
| A1 | AUD_R | Stereo audio input, right |
| A2 | MIC_IN | Adafruit MAX4486 microphone input |
| A3 | LED1 | Indicator LED 1 |
| A4 | SDA | I2C SDA, with 4.7k pullup |
| A5 | SCL | I2C SCL, with 4.7k pullup |
| A6 | LED2 | Indicator LED 2 |
| A7 | LED3 | Indicator LED 3 |
