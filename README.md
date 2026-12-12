# Sanjai Ananth C

[Explore my embedded software portfolio](https://sanjaiananth-25.github.io/sanjaiananth-25/)

I build firmware for ESP32 and Raspberry Pi Pico W boards. My projects cover the path from reading a sensor over I2C or an ADC to making a control decision and checking the result over serial.

## Selected projects

- [ESP32 hardware testing](https://github.com/sanjaiananth-25/ESP32-Hardware-Test) · I tested three boards individually over USB in VS Code with PlatformIO. Each joined a 2.4 GHz network and received an IP address. The Python runner checks board identity before recording a pass.
- [Smart Blind](https://github.com/sanjaiananth-25/Smart_Blind) · A BH1750 light reading sets the target for a servo. The firmware limits each change in the commanded angle and prints the control variables over serial.
- [Water Turbidity Monitor](https://github.com/sanjaiananth-25/Turbidity) · A Pico W averages ten ADC samples, converts the result into a relative index, and displays it on an I2C LCD. The same index can be logged to ThingSpeak.
- [Motor Detection](https://github.com/sanjaiananth-25/Motor-Detection) · An ESP32 reads three accelerometer axes and flags a configurable threshold. The serial trace exposes the raw values behind each decision.

## Planned project

**Three-board ESP-NOW test** · Planned milestone: power three boards together, send numbered packets from two senders, and record the acknowledgements received by each sender.
