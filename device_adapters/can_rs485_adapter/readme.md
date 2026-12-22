# CAN / RS485 isolated adapter

Plugs into the 10-pin connector of the ESP32 Bit Pirate Dock and adds an isolated CAN port and an isolated RS485 port. Requested in [issue #14](https://github.com/AndreiVladescu/ESP32-Bit-Pirate-Hardware/issues/14).

> **Status: v0.1, not yet built or tested.**

## Setup

Set the dock to **3V3**.

| Bus | Connector | Pins | Firmware settings |
|---|---|---|---|
| RS485 | J3, 5.08 mm screw terminal | A, B, GND | UART mode, RX = 17, TX = 18 (S3 DevKit defaults) |
| CAN | J4, 5.08 mm screw terminal | H, L, GND | CAN mode, SCK = 12, SI = 13, SO = 11, CS: see below |

### CAN chip select

The firmware fixes the CAN CS pin at compile time. On the S3 DevKit it is GPIO4, which is not on the dock's 10-pin connector. Choose one:

- **Custom build:** set `-DCAN_CS_PIN=10` and fit the JP1 jumper.
- **Stock firmware:** leave JP1 open and run a wire from GPIO4 on the dock header to the JP1 pin marked `GPIO4`. This only works with the dock at 3V3.

### Jumpers

| Jumper | Function |
|---|---|
| JP1 | CAN CS from IO10 |
| JP2 | 120 ohm CAN termination |
| JP3 | 120 ohm RS485 termination |

Fit a termination jumper only when the adapter is at the end of the bus.

## Notes

- J3 and J4 are the same part. Check the RS485 and CAN labels before wiring.
- RS485 direction is switched by the transceiver, so no DE pin is needed. Maximum 500 kbps. For faster links fit the pin-compatible THVD1426DR.
- R7 and R8 (680 ohm idle bias) are not fitted. Add them only if the bus has no bias of its own.
- CAN and RS485 can be used together, but they share one isolated ground. They are isolated from the dock, not from each other.
- The isolation is functional, for ground differences and 24 V systems. It is not a safety barrier for mains.
- Connect bus signals only. Do not connect 24 V to A, B, H or L.
- IO15 carries the MCP2515 interrupt. IO16 is unused.
