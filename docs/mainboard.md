# Mainboard

Read from photos of one opened unit, board `Linux 奥迪 TFT_V2.1`, `2026_05_08`. Markings are as printed. **Nothing here was measured or
connected**, so check ground and voltage yourself before attaching anything.

## Chips

| Ref | Marking | What it is |
|---|---|---|
| U18 | Allwinner T113-i | main processor |
| U14 | Artery `AT32…`, 64 pins, 8 MHz crystal | the MCU. The middle of the marking is covered; **[guess]** AT32F455 |
| U7 | PUYA `PY25Q256…` | 32 MB flash, 8 pins with exposed legs |
| by U18 | Micron, `PE937` | RAM |
| U15 | `TJA1042` | CAN transceiver, the only one fitted; U17 and U22 beside it are empty |
| U28 | Techpoint `TP6816` | video |
| U21, U13 | `BD37033FV`, `CS3818EO` | audio **[guess]** |
| U11 | shielded, two antenna leads | Wi-Fi and Bluetooth |

## Connectors and pads

| Ref | Printed | What it may be |
|---|---|---|
| J13 | `RST`, `GND`, the rest hidden by a cable | built-in microphone and reset button; its red ribbon runs to those two openings on the front |
| CON1, empty | 咪头复位座 (mic capsule and reset socket), `MIC+ MIC- RST GND` | same job as J13 with another plug **[guess]** |
| J2, two bare pads by U7 | `RX`, `TX` | Linux serial console, 3.3 V **[guess]** |
| J9, not fitted | 外置串口接口 (external serial port), `GND TX RX 5V` | which serial port is unknown |
| FPC1 | 烧录座子 (programming socket) | pinout unknown |
| CON4, not fitted | 外挂鼠标接口 (external mouse), `GND VCC KEY` and one unclear | |

**Correction, 2 January 2027:** this page first guessed that J13 was the MCU's debug port. It isn't. We don't know where that port is.

The MCU firmware has not been read. A clear photo of the full U14 marking would help.
