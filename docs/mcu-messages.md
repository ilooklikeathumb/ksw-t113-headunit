# Messages from the MCU

The T113's own CAN controllers are switched off. A separate microcontroller reads the car and sends Linux short messages on
`/dev/ttyS5` at 115200 baud. The GUI writes each one to the Android log, so you can read them **without opening the unit or sending
anything to the car**.

## Capture

With a [shell](access-and-backup.md):

```sh
adb -s <unit-ip>:5555 shell 'logcat -v time' | grep --line-buffered 'MCU To ARM'
```

Without a shell **[code]**: an empty `ksw_capture.txt` in the root of a USB stick makes the unit save a 20-second log to it.
That file holds everything, not only car messages, so remove Bluetooth lines before sharing it.

Do one thing at a time, and open and close a door before and after each test. The door shows up clearly in the log and wakes the
car's bus, which goes quiet after a few minutes.

## Format [unit]

```
F2 00 <cmd> <len> <data...> <chk>       chk = 0xFF - (sum of every byte after F2)
```

70 of 70 messages in our first log matched this checksum. Below, `d0` is the first data byte. Two-byte values are high byte first.

## Known messages

Most car data uses `cmd` = `A1`, with `d0` naming the kind.

| d0 | What | Fields | Source |
|---|---|---|---|
| `10` | body | `d1` bit 3 handbrake, `d1` bit 0 headlights / night mode, `d2` bit 0 seatbelt (1 = buckled) | [unit] |
| `12` | doors | `d1` bits: `10` front left, `20` front right, `40` rear left, `80` rear right, `04` trunk | [unit] |
| `13` | steering angle | `d1` bit 7 direction, the rest with `d2` = angle, apparently in degrees | [unit], seen in reverse |
| `14`, `15` | parking sensors | `d1..d4` | [code] |
| `17` | key | `d1` key number, `d2` 1 = pressed, 0 = released | [unit] |
| `19` | driving | see below | |
| `1A` | screen owner | `d1` 1 = this unit, 2 = factory radio | [unit] |
| `1C` | climate | `d3` left and `d4` right temperature: 16 + (value − 1) × 0.5 °C; `d10` what changed | left [unit], right [code] |

The steering message came about every 0.2 s while the wheel was turning, and only on a change. We saw −42 to 37, not full lock, and
haven't checked whether it is also sent when not in reverse.

Driving message (`d0` = `19`, 19 data bytes):

| Bytes | What | Source |
|---|---|---|
| `d7 d8` | speed, km/h | [code] |
| `d9 d10` | engine rpm | [unit] |
| `d11 d12` | fuel, litres | [unit], from two fill levels |
| `d13 d14` | outside temperature, signed, 0.1 °C | [unit], matches the cluster |
| `d16 d17 d18` | odometer, km | [unit], matches the cluster |
| the others | unknown | |

Other commands:

| cmd | What | Source |
|---|---|---|
| `11` | `d0` = 1–3 reverse, `d1` on/off; `d0` = 5 ignition, `d1` on/off | ignition [unit], reverse [code] |
| `12` | MCU version as text | [unit] |

Keys seen on our car: `14` NAV, `23` left wheel up, `24` left wheel down (decimal). The code also handles 8 home, 12 back, 16 mode,
17 phone, 25 play/pause, 30 answer and 31 hang up, which our car never sent.

**Nothing arrives on our car for:** the radio's knob and buttons, wheel voice, volume and OK, door locks, windows, turn signals.
That says what the MCU passes on, not what is on the car's bus.

## Open questions

- The unknown bytes in the driving message, and the climate flag bits in `d1`, `d2`, `d5`, `d6`
- What `/dev/ttyS4` (57600 baud, messages starting `AA B1`) is connected to
- The exact model of the MCU, an Artery AT32 ([mainboard](mainboard.md))
