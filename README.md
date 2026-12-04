# DS122 Switch — ESPHome

ESPHome firmware for a generic Tuya-style Wi-Fi relay switch built on the **DS122BW-FD-AB-V1** board (silkscreen "DHX 2111", dated 2021.1.25). The switch was originally converted to Tasmota and has since been moved to ESPHome for native Home Assistant integration.

## Hardware

| Item | Detail |
|---|---|
| PCB | DS122BW-FD-AB-V1 (DHX 2111) |
| Wi-Fi module | Tuya **TYWE3S** |
| MCU | **ESP8285H16** (ESP8266 core, 2 MB embedded flash, **DOUT** flash mode) |
| Relay | Fanhar W14-1A5T — 10 A @ 250 VAC / 15 A @ 125 VAC |
| Terminals | L (line in), L1 (switched line out), E (earth), N (neutral) |
| Controls | One push button (KEY1), one status LED (LED1) |

## Pin map

| GPIO | Function | Notes |
|---|---|---|
| GPIO13 | Relay | Active-high, through transistor driver |
| GPIO3 (RX) | Button (KEY1) | Active-low, internal pull-up. Serial logging must be disabled. |
| GPIO12 | Status LED | Active-high |

> This board does **not** match the Sonoff Basic layout (relay GPIO12 / button GPIO0 / LED GPIO13), even though the previous Tasmota install used that module profile.

## Features

- Relay exposed to Home Assistant as a switch, restoring its last state after power loss (`restore_from_flash`)
- Physical button toggles the relay locally, no Home Assistant required
- Status LED shows Wi-Fi/connection state
- Local web UI on port 80
- Wi-Fi signal and uptime sensors, restart button
- Fallback access point with captive portal if Wi-Fi is unavailable

## Installation

1. Copy `ds122-switch.yaml` into your ESPHome configuration.
2. Provide `wifi_ssid` and `wifi_password` in `secrets.yaml`.
3. Compile and install.

### First flash (serial)

> ⚠️ **Never connect the serial adapter while the switch is connected to mains.** The entire board is at line potential when powered from AC.

Solder leads to the TYWE3S module (antenna at top):

| Module pad | Connect to USB-serial adapter |
|---|---|
| TXD (right side, 1st pad) | RX |
| RXD (right side, 2nd pad) | TX |
| GPIO0 (right side, 5th pad) | GND during power-up (flash mode) |
| GND (right side, bottom pad) | GND |
| VCC (left side, bottom pad) | 3.3 V (not 5 V) |

Enter flash mode by holding GPIO0 to GND while applying power. Without RTS/DTR wired, power-cycle into flash mode before **each** esptool command.

Commands below use esptool v3.x syntax (newer versions use `read-flash` / `write-flash`):

```
# Back up the existing firmware (2 MB)
esptool.py --port COM4 read_flash 0 0x200000 backup_2mb.bin

# Erase
esptool.py --port COM4 erase_flash

# Write ESPHome (factory-format .bin) — DOUT mode is required for the ESP8285
esptool.py --port COM4 write_flash -fm dout 0x0 ds122-switch.factory.bin
```

Remove the GPIO0 jumper and power-cycle to boot.

### Coming from Tasmota (OTA)

Tasmota's **Firmware Upgrade** page can install the ESPHome build directly, but the uncompressed image may exceed Tasmota's free program space. Gzip the OTA-format `.bin` first and upload the `.bin.gz`. Serial flashing is the safer route.

### After the first flash

- Remove all flashing leads before reassembling. GPIO3 (RX) is the button, so anything left on RX will interfere with it.
- Subsequent updates are done over Wi-Fi.
- On 3.3 V bench power the relay will not click; its coil is powered from the mains supply rail. Test relay operation with the case closed on mains power.

## License

No license. All rights reserved.
