# SchultzController NextGen (PlatformIO)

## Revision History
- 2026-08-05: FW has been tested after compilation with Visual Studio Code and PlatformIO.
- 2026-08-05: 3-Lanes per slot has been tested successfully.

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

## G-code command reference (`src/gcode.cpp`)

All commands are M-codes sent as one line via serial.

General parameter rules:
- `N`: feeder number (required for feeder-specific commands)
- `N` valid range: `0` to `59` (`NUMBER_OF_FEEDERS - 1`, currently `LANES_PER_PORT=3`, `20` ports)
- `X`: command-specific parameter (optional or required depending on command)

Commands:

- `M115`
	- Parameters: none
	- Description: returns controller firmware name and version.

- `M600 N<feederNo>`
	- Parameters: `N` required
	- Description: pre-pick, opens shutter.

- `M601 N<feederNo> [X<override>]`
	- Parameters: `N` required, `X` optional
	- Description: advance tape.
	- `X` behavior: if `X >= 1`, feeder error is overridden/ignored.

- `M602 N<feederNo>`
	- Parameters: `N` required
	- Description: get feeder status.

- `M603 N<feederNo>`
	- Parameters: `N` required
	- Description: get feed count.

- `M623 N<feederNo>`
	- Parameters: `N` required
	- Description: clear feed count.

- `M604 N<feederNo>`
	- Parameters: `N` required
	- Description: get error 42 count.

- `M605 N<feederNo>`
	- Parameters: `N` required
	- Description: get error 43 count.

- `M606 N<feederNo>`
	- Parameters: `N` required
	- Description: get error 44 count.

- `M607 N<feederNo>`
	- Parameters: `N` required
	- Description: get reset count.
	- Note: reset count is stored in lane 1 field; odd `N` is internally adjusted to the previous lane.

- `M608 N<feederNo>`
	- Parameters: `N` required
	- Description: get pitch (`2 MM` or `4 MM`).

- `M628 N<feederNo>`
	- Parameters: `N` required
	- Description: toggle pitch between `2 MM` and `4 MM`.

- `M610 N<feederNo>`
	- Parameters: `N` required
	- Description: get feeder ID.
	- Note: ID is read from lane 1 field; response appends `L` or `R` to indicate left/right lane.

- `M640 N<feederNo> X<feederID>`
	- Parameters: `N` required, `X` required
	- `X` valid range: `0` to `65535`
	- Description: set feeder ID.
	- Note: command is internally normalized to lane 1 and clears second lane ID.

- `M630 N<feederNo>`
	- Parameters: `N` required
	- Description: read EEPROM (returns bytes 0..15 as hex).

- `M615 N<feederNo>`
	- Parameters: `N` required
	- Description: get feeder firmware version.

- `M650 N<feederNo>`
	- Parameters: `N` required
	- Description: start self-test.

- `M651 N<feederNo>`
	- Parameters: `N` required
	- Description: stop self-test.

- Unknown/empty M-codes
	- Behavior: ignored with an `ok unknown or empty command ignored` response.

## Notes
- The firmware behavior and source organization are intentionally preserved from the Arduino IDE version.
- Header include casing was normalized to `Arduino.h` for compatibility on case-sensitive toolchains.
# SchultzFeeder
