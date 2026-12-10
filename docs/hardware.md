# Hardware

Two board revisions exist. **Check which one you have before flashing firmware.**

| | Previous board (`PCB2`) | Revision `G0B1CBT3` (December 2026) |
|---|---|---|
| State | validated, −30 °C cold test passed | 100 units ordered, **not yet tested** |
| Firmware | release v2.0 | needs the changes [listed below](#firmware-changes-needed-for-g0b1cbt3) |
| MCU | STM32G0B1CBT6, LQFP48 | STM32G0B1CBU3, UFQFPN48, −40…+125 °C |
| CAN | 2 × | 2 × |
| RS485 | 1 × (SP3485) | removed |
| Second UART | USART6 on `PB8` / `PB9` | 2-pin connector on `PA2` / `PA3` |
| SD card detect | wired to `PA3` | **not routed to the MCU** |
| Clock backup | coin cell | CR2032 in holder, `VBAT` fed through BAT54S |
| Display | DWIN T5L 2.8", 320 × 240, on USART3 | unchanged |

## Revision G0B1CBT3

Changes were driven by part availability. Design files:
[`G0B1CBT3.PcbDoc`](../01_HARDWARE_ALTIUM/G0B1CBT3.PcbDoc), schematics, Gerber X2, NC drill and BOM in
[`01_HARDWARE_ALTIUM/`](../01_HARDWARE_ALTIUM/).

- **MCU package** changed from LQFP48 to UFQFPN48. Pin numbers are identical; the exposed pad is ground.
- Pins 30 / 31 are tied to ground / 3V3, so the `N` variant of the STM32G0B1 also fits.
  Do not drive `PC6` / `PC7`.
- Pins 29 / 32 are tied to ground. Do not drive `PA9` / `PA10`.
- **CAN transceivers:** two TCAN341x. Pin 5 of each has a network (10 kΩ to 3V3, 1 kΩ to the MCU,
  10 kΩ to ground on the MCU side, 100 nF) so that either variant can be used:
  `TCAN3414` (pin 5 = shutdown) needs the MCU pin **low**, `TCAN3413` (pin 5 = I/O supply) needs it **high**.

### Pin map

| Function | MCU pins |
|---|---|
| CAN 1 (BMS) | `PA11` RX, `PA12` TX · standby `PA8` · transceiver pin 5 `PB15` |
| CAN 2 (charger) | `PB0` RX, `PB1` TX · standby `PB14` · transceiver pin 5 `PB13` |
| Display (USART3) | `PB10` TX, `PB11` RX |
| UART connector | `PA2`, `PA3` |
| microSD (SPI1) | `PA4` CS, `PA5` SCK, `PA6` MISO, `PA7` MOSI |
| Buzzer | `PB2` |
| LED | `PB12` |
| Crystals | `PF0` / `PF1` 24 MHz · `PC14` / `PC15` 32.768 kHz |
| Programming | `PA13`, `PA14`, `NRST` |

Some nets are also connected to a second MCU pin, which must stay an input:
standby 1 to `PB8`, pin 5 of transceiver 1 to `PD2`, CAN 1 RX to `PA1` and to connector `J6` pin 3.

### Firmware changes needed for G0B1CBT3

> **Release v2.0 is for the previous board. Do not flash it unchanged on this revision.**

| Change | Reason |
|---|---|
| Do not initialise USART6 (`PB8` stays an input) | `PB8` shares the standby line of CAN transceiver 1; an idle UART output would keep it in standby |
| Drive `PB15` (and `PB13`) to the level that matches the fitted transceiver | otherwise pin 5 floats at about 1.7 V on transceiver 1 |
| Never drive `PA10` (the buzzer uses `PB2` only) | `PA10` is tied to ground |
| Build with card detect disabled (`SD_CD_KULLAN 0`) | the socket's detect contact does not reach the MCU |
| Move the UART BMS input to USART2 (`PA2` / `PA3`) | new connector position |

### Purchased parts that differ from the schematic export

| Ref | Schematic | Order list |
|---|---|---|
| IC2, IC3 | TCAN3414DR | TCAN3413DR |
| Q1 | AO3422 | GSF3400 |
| Q2 | SI7113ADN-T1-GE3 | SISA35DN-T1-GE3 |
| R18 | RC3216J202CS | CR1206-FX-2001ELF |
| Y2 | ECS-240-6-37B-7KM-TR | ECS-240-6-37QZ-RES-TR |

## Component grade

The board is built for cold environments, with an extended-temperature MCU and several automotive-qualified
passives. Qualification differs from part to part; it is not a board in which every component is AEC-Q
qualified. Check the BOM and the part datasheets before quoting a grade.

[← Back to README](../README.md)
