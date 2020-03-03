Bifröst is an WS2811 LED strip controller for Arduino Nano.

## Description

Bifröst is an expansion board for the Arduino Nano v3.x for control of WS2811-based addressable RGB LED strips. Four LED outputs are provided for driving multiple strips; however, the RAM limitations of the ATmega328p must be kept in mind. A stereo audio jack and a socket for an Adafruit MAX4466 electret microphone are present for music visualization applications.

Four pushbuttons and three status LEDs onboard permit physical user control. If different peripherals are desired, an auxiliary connection header is provided for adding off-board I/O.

A socket for an HC-05 module is present, permitting serial communication and programming over Bluetooth. I2C connectors are provided for chaining multiple boards. A microSD card socket is also provided for storage of configuration settings, animations, etc.

## Usage

1. Decide if you wish to power your LEDs through Bifröst. If so, connect one to four LED strips to the four LED output three-pin terminal blocks. Then connect external LED power to the VLED terminal.
   * PCB trace and copper limitations mean that Bifröst can likely handle only ~ 8-10 A total LED output current, and any more may destroy the board.
   * Bifröst does not have reverse polarity protection - mind the polarity!
   * WS2811-based LED strips are directional; be sure to connect each output data pin (the middle pin on the LED output terminals) to the input side of each LED strip.
2. If not powering LEDs through Bifröst, supply external power to your LED strips, and connect the LED power ground to the Bifröst system ground (through the GND input on any of the LED output terminals, the VIN terminal, or the VLED terminal). Then connect one output data pin to each of your LED strips.
3. Supply power to Bifröst
   * Either apply 7-12 V through the VIN terminal, or
   * If powering LEDs from 5 V, short jumper JP1 to connect VLED to the Arduino 5V bus
   * A typical setup, using a computer power supply, utilizes the 5V rails to power the LED strips and the 12V rail to separately power Bifröst.
4. Connect additional hardware if desired.
   * If you wish to use audio input from an audio source with an aux (3.5mm) cable, connect 
     * The input may be mono or stereo, but must be line level.
   * If you wish to use ambient sound, connect an [Adafruit MAX4466 microphone module](https://www.adafruit.com/product/1063) to the microphone connector.
   * A pair of I2C connectors is available for chaining boards together.
   * If you wish to connect other hardware (e.g. off-board LEDs, rotary encoders), the pins on the AUX connector may be used.
   * You may need to solder wires or 0.1" pins to the holes on the Bifröst PCB to attach additional hardware, depending on what is already on your board.
4. Develop your firmware
   * Refer to the Board Map page for documentation on connectors, jumpers, and pinout.
   * An [Arduino-based HAL](https://github.com/ElectronicToast/heimdall) is available.
   * [Example code](https://github.com/ElectronicToast/opi2020-rgb-leds) that uses the music analysis capabilities of the Arduino and the on-board audio hardware.
5. Deploy your firmware
   * See the Programming page for various methods on uploading the code to Bifröst.

## Errata

- __`ADC6` and `ADC7` cannot be used as digital pins on the Arduino Nano. Therefore, indicator LEDs `LED2` and `LED3` cannot be used.__
- __In order to not disable USB-serial programming when the HC-05 interface is enabled, short the RX solder jumper (JP3) using a 100 ohm resistor.__
- If a button input pin is used for high-speed output (e.g. driving additional LED strips), the 0.1 uF debounce capacitor on the button line must be removed.

## Connector Map

| Reference | Function | Description |
|---|---|---|
| J1 | VIN | External power input screw terminal block. Connected to Arduino VIN. |
| J2 | VLED | External LED power input screw terminal block |
| J3 | LED1 | LED output 1 |
| J4 | LED2 | LED output 2 |
| J5 | LED3 | LED output 3 |
| J6 | LED4 | LED output 4 |
| J7 | Audio jack | Stereo 3.5mm TRS audio input |
| J8 | Mic | Socket for Adafruit MAX4486 microphone module, 3V3 power |
| J9 | I2C | I2C connector |
| J10 | I2C | I2C connector |
| J11 | HC-05 | Socket for HC-05 Bluetooth module for wireless serial programming |
| J12 | microSD | microSD card socket |
| J13 | AUX | Connector for alternate use of pushbutton and indicator LED GPIOs |

## Jumper Map

| Reference | Function | Description |
|---|---|---|
| JP1 | Power | Short to connect VLED to VIN. Do not use if VLED is 5V. |
| JP2 | Reset | Short to connect reset to HC-05 state line |
| JP3 | RX | Short to connect HC-05 TX to Arduino RX |
| JP4 | TX | Short to connect HC-05 RX to Arduino TX |

Do not attempt to draw more than several amps through the LED output connector power pins.

## Arduino Pin Map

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

# Licensing

This PCB design is released under the terms of the MIT License. The Ruddock House crest is copyright of Ruddock House, 2011-2020, and used with permission.