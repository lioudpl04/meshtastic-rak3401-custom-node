# Custom Meshtastic RAK3401 Node

Custom Meshtastic firmware configuration for RAK3401 1W with RAK19011 display/button and RAK13800 W5100S Ethernet.

## Hardware

- Main board: RAK3401 1W (nRF52840)
- Display/button: RAK19011
- Ethernet: RAK13800 W5100S
- Buzzer: RAK18001
- Slot B: RAK1901
- RTC: RAK12002
- GPS: RAK12501

## RAK19011 button

SW1 connected to RAK3401 P1.01 (GPIO 33).

- BUTTON_PIN: 33
- BUTTON_ACTIVE_LOW: true
- BUTTON_ACTIVE_PULLUP: true

## RAK13800 Ethernet

| Signal | Configuration |
|---|---|
| Chip Select | GPIO 24 |
| Reset | GPIO 25 |
| SPI | SPI1 |

The Ethernet library uses Meshtastic SPI locking to coordinate access with the LoRa radio.

Modified library files:
- Ethernet.cpp
- EthernetClient.cpp
- socket.cpp
- w5100.cpp

## Firmware

Base: Meshtastic `v2.7.26.54e0d8d`

PlatformIO environment: `rak3401-1watt`

Build command:

`pio run -e rak3401-1watt`

## Test status

- RAK19011 display: tested
- RAK19011 button: tested
- Ethernet link and LAN connectivity: tested
- Long-term Ethernet stability: not yet verified

## Repository contents

- `variants/nrf52840/rak3401_1watt/`
- `lib/RAK13800-W5100S-Meshtastic/`

This is a customization package, not a complete standalone Meshtastic firmware repository.

## Credits

Based on Meshtastic firmware and the RAKWireless RAK13800 W5100S Ethernet library. Original license and attribution files are retained.
