# SchultzController NextGen (PlatformIO)

This folder is a PlatformIO port of the original Arduino IDE project from `Firmware/SchultzController`.

## Target
- Board: Arduino Nano Every
- PlatformIO board id: `nano_every`
- Framework: Arduino
- Serial monitor baud: 115200

## Project layout
- `platformio.ini` PlatformIO configuration
- `src/SchultzController.ino` Main sketch entry points (`setup`, `loop`)
- `src/gcode.ino` G-code parser and command handling
- `src/Feeder.cpp` Feeder communication implementation
- `include/Feeder.h` Feeder class interface
- `include/config.h` Project configuration and command constants

## Build and upload
From this folder:

- Build: `pio run`
- Upload: `pio run -t upload`
- Monitor: `pio device monitor`

Or open this folder with the PlatformIO extension in VS Code and use its Build/Upload actions.

## Notes
- The firmware behavior and source organization are intentionally preserved from the Arduino IDE version.
- Header include casing was normalized to `Arduino.h` for compatibility on case-sensitive toolchains.
# SchultzFeeder
