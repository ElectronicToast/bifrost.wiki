# Usage Guide

## Power
1. Decide if you wish to power your LEDs through Bifröst. If so, connect one to four LED strips to the four LED output three-pin terminal blocks. Then connect external LED power to the VLED terminal.
   * PCB trace and copper limitations mean that Bifröst can likely handle only ~ 8-10 A total LED output current, and any more may destroy the board.
   * Bifröst does not have reverse polarity protection - mind the polarity!
   * WS2811-based LED strips are directional; be sure to connect each output data pin (the middle pin on the LED output terminals) to the input side of each LED strip.
2. If not powering LEDs through Bifröst, supply external power to your LED strips, and connect the LED power ground to the Bifröst system ground (through the GND input on any of the LED output terminals, the VIN terminal, or the VLED terminal). Then connect one output data pin to each of your LED strips.
3. Supply power to Bifröst
   * Either apply 7-12 V through the VIN terminal, or
   * If powering LEDs from 5 V, short jumper JP1 to connect VLED to the Arduino 5V bus
   * A typical setup, using a computer power supply, utilizes the 5V rails to power the LED strips and the 12V rail to separately power Bifröst.

## Peripherals
4. Connect additional hardware if desired.
   * If you wish to use audio input from an audio source with an aux (3.5mm) cable, connect the audio source to the onboard aux jack. The input may be mono or stereo, but must be line level.
   * If you wish to use ambient sound, connect an [Adafruit MAX4466 microphone module](https://www.adafruit.com/product/1063) to the microphone connector.
   * A pair of I2C connectors is available for chaining multiple Bifrösts together. If desired, connect one Bifröst to the next using one I2C connector on each board.
   * If you wish to connect other hardware (e.g. off-board LEDs, rotary encoders), the pins on the AUX connector may be used.
   * You may need to solder wires or 0.1" pins to the holes on the Bifröst PCB to attach additional hardware, depending on what is already on your board.
5. Bluetooth programming setup
   1. If you wish to use Bluetooth programming in your application, set up an HC-05 Bluetooth module for Arduino programming according to [this tutorial](https://makezine.com/projects/diy-arduino-bluetooth-programming-shield/). 
   2. Short jumpers J2 and J4, and close jumper J3 with a small (~100 ohm) resistor.
   3. Plug the configured HC-05 into the HC-05 socket on Bifröst.

## Development
6. Develop your firmware
   * Refer to the Board Map page for documentation on connectors, jumpers, and pinout.
   * An [Arduino-based HAL](https://github.com/ElectronicToast/heimdall) is available. The HAL exposes functions for reading the audio and microphone inputs, reading the on-board buttons, and lighting the on-board status LEDs.
   * [Example code](https://github.com/ElectronicToast/opi2020-rgb-leds) that uses the music analysis capabilities of the Arduino and the on-board audio hardware.
7. Deploy your firmware
   * See the Programming page for various methods on uploading the code to Bifröst.
