# How we worked it out

In this order, so each step could be undone or didn't touch the unit:

1. **Log first.** Settings → SystemInfo → Capture Logs writes a log to a USB stick. That alone gave the versions, partition names and
   the MCU message format.
2. **Look for a way in, read-only.** A port check found adb open on 5555.
3. **Back up everything** before changing anything, then compare the reads.
4. **Unpack offline.** The visible part (mtd2) is an ordinary SquashFS. Layouts (`.ftu`) are compressed JSON with a small header. The GUI
   library keeps its function names, so `objdump` output is readable.
5. **Match code to the car.** We read what the GUI does with each MCU message, then did one thing at a time in the car and checked the
   log. This caught mistakes: outside temperature turned out to be in bytes we had first guessed were engine temperature.
6. **Test changes off the car.** We ran the unit's screens on a PC before flashing any change.
7. **Flash only the visible part.** Changes go in through the unit's own USB updater and touch mtd2 only. A stock image made from the
   backup is the way back.

Steps 6 and 7 will be documented with the modifications.

## Useful related projects

- [tc002-customisation](https://github.com/atomicstack/tc002-customisation): another FlyThings device; its update file has the same layout
- [chinesebmwheadunits](https://github.com/chinesebmwheadunits): KSW Android screens for BMW; the MCU message format matches ours
- [Unofficial KSW FAQ](https://kamilbrk.github.io/headunits): Android units
