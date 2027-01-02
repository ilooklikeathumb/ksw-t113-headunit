# Adding a reverse camera

An aftermarket camera works on our A4 B8.5, which has a manual gearbox and no factory camera. Ours is a 12 V trunk-handle camera
(COIKA C-901A) with cuttable wire loops that set its output.

## Wires on the back of the screen [unit]

| Wire | Label | What it is |
|---|---|---|
| brown | 倒车检测 BACK | reverse detect, **input**: needs 12 V while in reverse |
| red | 点火检测 ACC | ignition detect, **input**. Not a 12 V source for the camera |
| blue | 摄像头供电 CCD 12V | camera power, output. We didn't use it or measure what it can supply |
| yellow RCA | | camera picture in |

Names and directions are from the labels. We connected brown and the yellow RCA.

## Reverse light wires at the tail lights

There is no reverse wire at the screen, so the signal comes from a tail light. Colours and pins for the B8 A4, A5 and Q5 are
from [this AudiWorld thread](https://www.audiworld.com/forums/audio-video-security-discussion-15/where-my-reverse-trigger-wire-3083705/);
we have not confirmed the pin numbers on our car:

| Side | Reverse light wire | Connector |
|---|---|---|
| right | **black/white** | pin 1, black 17-pin |
| left | **plain black** | pin 14, brown 17-pin |

**Check with a meter before you cut or tap:** ignition on, engine off, the wire should read about 12 V in reverse and 0 V out of reverse.

Use this wire only to switch a relay, not to power the camera. Afterwards, check that the reverse light still works and the cluster shows no
bulb fault. One owner in that thread got both problems, with a relay connected, until the wire was taken off again.

## Relay wiring [unit]

This is how our car is wired, using the right tail light:

| Relay pin | Goes to |
|---|---|
| 86 | reverse light wire (right side, black/white) |
| 85 | ground, together with the camera's black wire |
| 30 | **fused** 12 V from the trunk fuse panel, with an add-a-fuse tap |
| 87 | red wire at the trunk end of the camera's extension cable |

At the screen, two connections: the cable's thin yellow wire to the screen's **brown** wire, and the cable's RCA to the yellow RCA.

In our cable the thin yellow wire and the red wire are joined inside (checked with a meter), so the relay powers the camera and triggers the
screen together. Check yours the same way; cables differ.

Both fuse rails in our trunk have constant 12 V, even with the key off, so any slot works. The camera still only gets power in reverse,
because the relay switches it.

**Any generic 4-pin 12 V relay will do**, as long as it is normally open: 30 and 87 connect only while in reverse. Ours came from a parts bin.
If yours has a diode across the coil, 85 and 86 must go the right way round.

## Settings in the factory menu

How to open it: [Settings](settings-and-usb.md#factory-menu-unit).

- **Camera selection:** Aftermarket.
- **Signal type:** must match the camera. Ours works on **AHD 720P 25Hz** with its green loop cut, and on **CVBS NTSC** with the loop
  joined **[unit]**. Loop colours are the camera's, so check its own instructions.
- **Gear Protocol: Automatic Gear 2**, even though the car is manual. The picture stays on while in reverse. On "Manual Gear" it went off
  after 2 seconds, and before the camera was fitted that setting also opened the reverse screen while driving **[unit]**.

After that, the screen stayed normal on a test drive and the camera came up in reverse **[unit]**.

## Guide lines

The unit draws its own lines, and they follow the steering wheel on our car **[unit]**. The setting is "Reversing trajectory".
Many cameras add fixed lines of their own; on ours the white loop controls those.

## Saved values

In `/data/zkapp.cfg`:

| Key | Values | Source |
|---|---|---|
| `reversingCameraSelection` | 0 aftermarket, 1 OEM, 2 360° | [code], 0 [unit] |
| `reversingCameraType` | 1 AHD 1080P30, 2 AHD 1080P25, 3 AHD 720P30, 4 AHD 720P25, 5 CVBS NTSC, 6 CVBS PAL | [code], 1 and 4 [unit] |
| `reversingTrack` | 1 = moving guide lines on | [unit] |
| `gearType` | 2 = Automatic Gear 2 | [unit] |
