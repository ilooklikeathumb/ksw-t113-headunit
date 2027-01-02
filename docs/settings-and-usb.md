# Settings, car profiles and USB stick files

## Where settings live [unit]

All in mtd5, mounted at `/data`:

| File | What |
|---|---|
| `zkapp.cfg` | live settings, JSON |
| `ksw_factory.cfg` | factory values, restored by a factory reset |
| `ksw_factory_can_protocol.cfg` | list of car data profiles ([copy](../tables/ksw_factory_can_protocol.cfg)) |
| `ksw_factory_car_display.cfg` | list of factory display types ([copy](../tables/ksw_factory_car_display.cfg)) |

Two numbers choose the car: `canProtocolSelection` and `carTypeSelection`. The factory menu shows them as [id − 60] and [id − 50].

| id | Car data profile | id | Car data profile |
|---|---|---|---|
| 60 | Q5_3G | 66 | Q3_3G |
| 61 | Q5_3G+ | 67 | Q3_3G+ |
| 62 | MIB_A4L | 68 | Q7_2G_3G |
| 63 | MIB_A3 | 69 | Q7_3G+ |
| 64 | A6L(12-15) | 70 | A6L(16-18) |
| **65** | **Q5_LOW** | 71 | TS-A6L(16-18) |

| id | Factory display |
|---|---|
| 50 | 3G_800x480 |
| 51 | 3G_800x480_A |
| **52** | **A4_Q5(2013~2017)_A3(2014~2016)_400x240** |
| 53 | Q7(3G LOW)_400x240 |
| 54 | Q3_400x240 |
| 55 | A6(2G,2008)_480x240 |
| 59 | MIB1_A3_400x240 |
| 60 | MIB2_800x480_1054 |
| 61 | MIB2_A6L(2016~2018)_800x480_1018 |
| 62 | MIB2_1024x480 |
| 63 | MIB2+_Q3_1280x720 |
| 64 | MIB3(A4L-2020)_1540x720 |

Bold = how our A4 B8.5 Concert unit shipped. It works, although the list has no entry for that car. If yours works, leave it alone.

**False reverse screen on a manual car [unit]:** with Gear Protocol on "Manual Gear", our unit jumped to the reverse camera while
driving. "Automatic Gear 2" stopped it, and is also the setting that works with a [reverse camera](reverse-camera.md).

## Factory menu [unit]

Settings → FactorySettings → "Factory Settings" (not "Factory Reset") → code **`1314`** → Enter. The code is the same across these units.

It holds the car data profile, display type, knob, gear, microphone and wheel key options. Photograph every page before you change
anything, and change one option at a time.

Two buttons under Settings → SystemInfo to leave alone: **"MCU Update"** flashes the MCU from a USB stick, and **"Check"** next to the app
version contacts the update server if the unit has internet.

## Two microphones

The unit can use either of two microphones:

| Microphone | Where |
|---|---|
| built-in | behind the small opening next to the reset button, on the front **[unit]** |
| external | the kit's microphone, on the 3.5 mm jack labelled MIC on the harness **[unit]**. Ours is mounted in the overhead console |

**"MIC Selection"** in the factory menu chooses between External and Internal (`micType` in `zkapp.cfg`: 0 external, 1 internal). Linux only
passes the choice to the MCU and always records the same voice input **[code]**, so any switching happens outside Linux. They are
alternatives: the second channel it records is for echo cancelling, not a second voice microphone **[code]**.

**Not settled: whether the setting really switches them.** Ours was last read as External, yet on a call, tapping the built-in microphone
sounded louder to the other person than tapping the external one. We haven't yet compared both settings.

To check yours, call your own voicemail through the unit, tap each microphone and say a sentence, then repeat on the other setting. Judge by the
sentence, because taps also travel through the plastic. Results are welcome as an issue.

"Mic Gain" under Settings → Sound affects Android Auto and CarPlay voice **[code]**. We found no link from it to ordinary Bluetooth calls.

## Files the unit looks for on a USB stick

Use FAT32 on an MBR partition table. Files go in the root unless a folder is given.

| File | Effect | Source |
|---|---|---|
| `boot_logo.jpg` | replaces the boot logo, after a prompt | [unit] |
| `update.img` | firmware update, after a prompt | [unit] |
| `ksw_capture.txt` (empty) | saves a 20-second log to the stick | [code] |
| `ksw_debug.txt` (empty) | switches the port to USB adb; the setting is saved | [code] |
| `screenshot/` (folder) | screenshots are saved here | [code] |
| `OEM/ksw_factory_config.xml` | imports factory settings | [code] |
| `ksw_mcu_update.bin`, `ksw_mcu_update_auto.bin`, `ksw_mcu_update_d.bin` | **flashes the MCU: never leave one on a stick** | [code] |

**Boot logo:** baseline JPEG, sRGB, landscape, not rotated. 1280×480 under 100 KB shows centred with black around it; 1920×720 fills the
screen (ours was 111 KB). Portrait 720×1920 is refused as too large, and portrait 480×1280 didn't work. The old logo isn't kept, so back up
mtd4 first.
