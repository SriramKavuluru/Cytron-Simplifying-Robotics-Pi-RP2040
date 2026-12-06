# Cytron Maker Pi RP2040

![Cytron Maker Pi RP2040 board diagram](images/Cytron_Pi2040_Simplifiying_Robo.jpg)

Cytron's Maker Pi RP2040 is a robotics controller board based on the Raspberry Pi RP2040 microcontroller. It combines a dual-channel DC motor driver, servo motor ports, Grove I/O connectors, LEDs, a piezo buzzer, and pushbuttons in a compact Maker-series board.

## Overview

The Maker Pi RP2040 includes:

- Two channels for brushed DC motors or one bipolar/unipolar stepper motor
- Four servo motor ports
- Seven Grove I/O ports
- Built-in quick-test buttons and motor status LEDs
- An onboard 1-cell LiPo/Li-Ion battery charger
- A piezo buzzer with a mute switch
- Two programmable pushbuttons
- Two RGB NeoPixel LEDs
- Mounting holes compatible with LEGO and M3 hardware

The DC motor driver supports a voltage range of 3.6 V to 6 V and can supply up to 1 A continuously per channel. The motor voltage and servo voltage depend on the power source connected to the board.

## Board Features

| Feature | Description |
|---|---|
| Microcontroller | Raspberry Pi RP2040 |
| Processor | Dual-core Arm Cortex-M0+ |
| Processor speed | Up to 133 MHz |
| Internal RAM | 264 KB |
| Flash memory | 2 MB onboard |
| GPIO pins | 30 pins, including 4 analog inputs |
| DC motors | 2 channels with quick-test buttons |
| Stepper motor | 1 bipolar or unipolar motor |
| Servo motors | 4 ports |
| Grove ports | 7 ports supporting digital, analog, I2C, SPI, and UART interfaces |
| Status LEDs | 13 GPIO status indicator LEDs |
| RGB LEDs | 2 x WS2812 NeoPixel LEDs |
| Audio | 1 piezo buzzer with mute switch |
| Pushbuttons | 2 programmable buttons |
| Mounting holes | 4 x 4.8 mm LEGO-compatible holes and 6 x M3 screw holes |

## Power Supply

The board can be powered by one of the following sources:

| Power source | Voltage |
|---|---|
| Micro USB | 5 V |
| 1-cell LiPo/Li-Ion battery | Board-compatible single-cell voltage |
| VIN terminals | 3.6 V to 6 V |

Use only one power source at a time. An onboard power switch controls power to both the controller board and the connected motors. The board provides automatic power selection and includes over-charge and over-discharge protection for a 1-cell LiPo/Li-Ion battery.

## RP2040 Specifications

| Component | Specification |
|---|---|
| SRAM | 264 KB in six independent banks |
| External flash | Support for up to 16 MB through a dedicated QSPI bus |
| DMA | DMA controller |
| Bus architecture | Fully connected AHB crossbar |
| Math peripherals | Interpolator and integer divider |
| Voltage regulation | On-chip programmable LDO for core voltage |
| Clock generation | 2 on-chip PLLs for USB and core clocks |
| GPIO | 30 pins, of which 4 support analog input |

## Peripheral Interfaces

| Peripheral | Quantity |
|---|---|
| UART | 2 |
| SPI controller | 2 |
| I2C controller | 2 |
| PWM channel | 16 |
| USB | 1.1 controller and PHY with host and device support |
| PIO state machine | 8 |

## Programming and Quick Start

CircuitPython is preloaded on the Maker Pi RP2040, along with a simple demonstration program.

1. Connect the board to a computer with a micro-USB cable.
2. Turn on the board.
3. Listen for the startup melody and observe the LED light sequence.
4. Press the GP20 and GP21 buttons to toggle the LEDs and control connected DC or servo motors.

The board is compatible with software, firmware, libraries, and resources developed for the Raspberry Pi Pico.

Other supported development options include:

- MicroPython
- C/C++
- Arduino through the Pico/RP2040 ecosystem

## Product Specifications

| Specification | Value |
|---|---|
| Item type | Controller/development board |
| Model | Cytron Maker Pi RP2040 |
| Model series | Maker Series |
| Peak current | 80 A |
| Continuous discharge current | 1 A |
| Channel current rating | 1.5 A |
| Operating mode | PWM |
| Supply voltage | 3.6 V to 6 V |
| Operating voltage | 3.6 V to 6 V |
| Motor channel count | 2 |
| LED indicator | Yes |
| Cooling fan | No |
| Shipping weight | 0.069 kg |
| Shipping dimensions | 10 x 7 x 3 cm |

## Documents

- [Board schematic](documents/CytronRP2040/Cytron%20RP2040%20Board%20schmatic.pdf)
- [Board datasheet](documents/CytronRP2040/Cytron%20RP2040%20Board%20datasheet.pdf)

## Source

- [Robu.in product page](https://robu.in/product/cytron-maker-pi-rp2040-simplifying-robotics-with-raspberry-pi-rp2040/)
