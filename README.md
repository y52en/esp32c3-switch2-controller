# ESP32-C3 Switch 2 Controller

[日本語](README.ja.md)

Experimental firmware for using an ESP32-C3 as a Bluetooth LE controller for Nintendo Switch 2. It accepts controller state over USB Serial/JTAG using EasyCon HID frames and sends rumble feedback and diagnostics back over the same interface. No Node.js, browser or cloud service is required by the firmware.

For remote browser control and a ready-to-use host application, see [switch2-remote-controller](https://github.com/y52en/switch2-remote-controller). For custom host applications, see [the serial protocol](docs/serial-protocol.md).

Unofficial project, not affiliated with or endorsed by Nintendo. Console updates may affect compatibility. This firmware uses an experimental, non-standard 5 ms BLE connection interval.

## Supported boards

- Generic 4 MB ESP32-C3 boards with native USB Serial/JTAG: `headless` (default).
- 2424S012C with GC9A01 round LCD: `lcd-2424s012c`.

The headless profile does not initialize the LCD SPI bus or GPIOs. LCD wiring on the 2424S012C is RST=1, DC=2, BL=3, SCK=6, MOSI=7, CS=10; do not attach conflicting peripherals.

## Build and flash

Install [uv](https://docs.astral.sh/uv/) and run from this repository root:

```sh
uv sync --frozen
uv run --frozen python scripts/firmware.py build --profile headless
uv run --frozen python scripts/firmware.py upload --profile headless --port COM3
```

For the 2424S012C, replace `headless` with `lcd-2424s012c`. Replace COM3 with the actual USB serial port (e.g. /dev/ttyACM0 on Linux or /dev/cu.usbmodem* on macOS).

The wrapper keeps the PlatformIO core and patched ESP-IDF 6.0.1 isolated in `.cache`, verifies the pinned source and library hashes, and checks the chip before flashing. Do not substitute a global PlatformIO invocation: the experimental BLE interval requires the wrapper's compatibility changes.

## Pairing and operation

1. Flash the appropriate profile and reconnect with a USB data cable.
2. Start an EasyCon-compatible host (e.g. the linked remote controller).
3. Open the Switch 2 controller pairing screen and send L + R until the emulated controller appears. Complete pairing on the console.
4. Confirm each button and stick locally before remote use.

Pairing information is stored in flash. Send the current input state periodically while controlling the device, and send neutral state before closing the host. If fresh input stops for 1.2 seconds, the firmware clears queued input and returns to neutral. BLE notification/queue stalls have bounded recovery.

## Development and releases

Both profiles are built in CI. Use a tagged version with a compatible host; starting with v0.1.0, the serial format documented here is the same as the original integrated firmware. See [Releases](https://github.com/y52en/esp32c3-switch2-controller/releases) for versions.

Build success alone does not certify hardware compatibility. Check pairing, input, vibration, and the watchdog on a physical console before publishing release binaries.

```sh
uv run --frozen python scripts/check_public_tree.py
```

## Origin and license

Extracted from switch2-remote-controller, with firmware history retained. The original upstream firmware is zhantss/ESP32-BLE5-NSController-Emulator. Project code is MIT; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md), [LICENSE.upstream](LICENSE.upstream) and the bundled Espressif library license.
