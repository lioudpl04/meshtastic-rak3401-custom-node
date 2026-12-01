# Installation Guide

This repository contains custom files for the RAK3401 Meshtastic node. It is a customization package, not a standalone firmware repository.

## Installation

1. Clone the official firmware: `git clone https://github.com/meshtastic/firmware.git`
2. Enter the firmware folder: `cd firmware`
3. Checkout the base revision: `git checkout 54e0d8d`
4. Copy `variants/nrf52840/rak3401_1watt/` and `lib/RAK13800-W5100S-Meshtastic/` into the firmware root. Do not replace the complete `lib` directory.
5. Build with: `pio run -e rak3401-1watt`

If pio is not in PATH, use: `& "C:\Users\pavlo\.platformio\penv\Scripts\pio.exe" run -e rak3401-1watt`

## Hardware
- Main board: RAK3401 1W
- Display/button: RAK19011 (SW1, GPIO 33)
- Ethernet: RAK13800 W5100S (CS GPIO 24, RESET GPIO 25, SPI1)
- Buzzer: RAK18001
- Slot B: RAK1901
- RTC: RAK12002
- GPS: RAK12501

## Test status
- Display: tested
- Button: tested
- Ethernet link and LAN connectivity: tested
- Long-term Ethernet stability: not yet verified

## Credits
Based on Meshtastic firmware and the RAKWireless RAK13800 W5100S Ethernet library. Original license and attribution files are retained.
