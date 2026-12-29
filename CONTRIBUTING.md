# Contributing

Useful things to send, as an issue or a pull request:

- **A unit report:** your car, screen size, versions and profile numbers, and what works. There's an issue form for it.
- **MCU messages** we haven't identified, with what you were doing at the time.
- **Corrections**, especially where your unit behaves differently from ours.
- **Tried something marked [code] or [guess]?** Tell us the result, including when it failed.

Say how you know: **[unit]** you saw it happen, **[code]** you read it in the firmware, **[guess]** neither.

## Remove private data first

Don't post flash dumps, mtd5 or anything from `/data`, firmware files, or full logs. They can contain licence and pairing keys, phone names,
contacts, Wi-Fi names and MAC addresses. For car data, post only the `MCU To ARM` lines. The driving message (`A1`, `d0` = `19`) includes
your odometer reading. Remove location data from photos, and cover number plates and VINs.

Contributions are published under the MIT licence.
