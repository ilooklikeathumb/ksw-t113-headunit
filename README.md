# KSW / Luyang T113 Linux head unit: notes and methods

Notes on an aftermarket **Linux** screen for cars that keep their factory radio. It sits between the radio and the display and adds
wireless Android Auto and CarPlay. It is not an Android tablet, so most guides for "KSW" Android screens don't apply.

This first release covers what the unit is, how to get a shell, how to back it up, and how to read the car data it receives.
Our screen modifications come later. Corrections and reports from other units are welcome: see [CONTRIBUTING.md](CONTRIBUTING.md).

**Tested on one unit:** STWEI 8.8" 1280×480, variant "13-16 A4 8.8 Low 2G", in an Audi A4 B8.5 with the Concert radio (no MMI).
Other sizes, cars and firmware versions may differ.

Each fact is marked where it matters: **[unit]** seen on the real unit, **[code]** read from its firmware but not tried,
**[guess]** our best reading.

![The 8.8 inch unit, loose and fitted in an Audi A4 and A5 dashboard](images/unit-8.8-seller-photo.jpg)

*Seller's product picture, from the [STWEI listing on AliExpress](https://www.aliexpress.com/item/1005012000285700.html). Ours is the
A4 2013-2016 version on the left.*

## The hardware

| | |
|---|---|
| Processor | Allwinner T113-i, 2× Cortex-A7, 256 MB RAM |
| Storage | 32 MB SPI NOR flash, no eMMC |
| Wi-Fi / Bluetooth | Realtek RTL8733BS |
| System | Linux 5.4.61, musl, Android-style logging and adb |
| Screens | FlyThings `zkgui`; layouts are `.ftu` files, the logic is in `libzkgui.so` |
| Phone connection | Android Auto, CarPlay, AirPlay, Miracast, HiCar and CarLife are in the firmware |
| Phone software | Luyang `lylink`, the vendor's program that runs those connections |
| Car data | A separate microcontroller (MCU, an Artery AT32) reads CAN and passes messages to Linux over a serial port |

Versions on our unit (Settings → SystemInfo): OS `20260109-57C53C4F-LVDS8.8`, App `AD-Ge-20261009_151844`,
MCU `881670tKSW-ADg-FLU-ZK-261016`.

## Flash layout [unit]

| Partition | Size | Name | Contents |
|---|---|---|---|
| mtd0 | 384 KB | uboot | boot code |
| mtd1 | 6 MB | boot | kernel, with the base system built in |
| mtd2 | 21.4 MB | res | everything you see: pictures, layouts, text, GUI library (SquashFS, xz) |
| mtd3 | 3 MB | config | despite the name: codecs and the Wi-Fi driver (SquashFS, xz) |
| mtd4 | 256 KB | boot_logo | boot logo, a copy of the device tree, touch calibration |
| mtd5 | 1 MB | data | all settings, plus Bluetooth and licence data (JFFS2) |
| mtd6 | 0 | UDISK | empty |

## Guides

- [Shell access and full backup](docs/access-and-backup.md): do this before changing anything
- [Messages from the MCU](docs/mcu-messages.md): doors, speed, rpm, temperature, wheel keys
- [Settings, car profiles, microphones and USB stick files](docs/settings-and-usb.md)
- [Adding a reverse camera](docs/reverse-camera.md): wires, signal type, gear setting
- [Mainboard](docs/mainboard.md): chips, connectors and pads
- [How we worked it out](docs/methods.md)

## Network and privacy: what we know and don't

- **Through your phone: still open.** With Android Auto or CarPlay, the unit is connected to a phone that usually has internet. We looked
  once, for about a minute, during wireless Android Auto: the main routing table had no internet route, and the only TCP connection was
  the one to the phone **[unit]**. That doesn't rule out short bursts, or data carried inside the Android Auto or Bluetooth link,
  which we have not captured.
- **On its own Wi-Fi connection:** in a 10-minute capture on a hotspot without internet, it asked for nothing when it booted or joined.
  Pressing "Check for update" made it look up `iotapi.abupdate.com` **[unit]**. What it does with real internet is untested.
- **It contains an Adups update client [code]**, whose settings include forced download and forced install.
- **Root adb is open on port 5555 with no password [unit].** Anyone on the same network as the unit has full control of it. That is the
  reason to keep it off home or shared Wi-Fi. Doing so does not settle the phone question above.
- It asks the phone for contacts and call history over Bluetooth. You can refuse this in the phone's Bluetooth settings.

**Help wanted:** a capture of the traffic between the unit and a phone while Android Auto or CarPlay is running.

## Status

| | |
|---|---|
| Shell, full backup, unpacking the firmware | works |
| Reading car messages | works; several fields still unknown |
| Custom home screen, dashboard, colours, outside temperature | running in the car since December 2026; release to follow |
| Reverse camera | works, with guide lines that follow the steering wheel |
| MCU firmware | not read; the chip is an Artery AT32, exact model unknown |
| Factory knob and radio buttons | nothing reaches Linux on our car |

## Not included, on purpose

No vendor firmware, dumps, keys, licence data or raw logs. Please don't post yours either: a dump holds your unit's keys, and logs
can hold Bluetooth pairing keys and phone details.

MIT licence, except the product picture, which belongs to the seller. Not affiliated with any screen or car maker. You can brick a unit doing this; it's at your own risk.
