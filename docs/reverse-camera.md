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

Our wiring plan was a relay in the trunk, switched by the reverse light, feeding fused 12 V to the camera and to brown, so the lamp wire
only carries the relay coil. We did not trace the finished wiring wire by wire. Check yours with a meter before connecting brown.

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
