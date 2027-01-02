# Shell access and full backup

Reading the flash changes nothing on the unit. Do it before any modification, and keep the result private.

Two ways in: over Wi-Fi, which changes no settings in the factory menu, or over a USB cable, which is simpler and faster.

## Shell over Wi-Fi [unit]

The unit runs adb as root on TCP port 5555 and doesn't ask for authorization. Ports 22, 23, 80, 2323 and 8080 were closed.

1. Make a hotspot **without internet**. We used a rooted Android phone with its own Wi-Fi and mobile data off. A laptop hotspot should
   also work **[guess]**.
2. On the unit, join that hotspot from its Wi-Fi menu. It remembers the network and rejoins by itself.
3. Find the unit's address in the hotspot's client list, then from a device on that hotspot:

```sh
adb connect <unit-ip>:5555
adb -s <unit-ip>:5555 shell
```

On a phone, Termux with `android-tools` works as the adb client. Many phones don't route a USB-connected PC into their hotspot, so
run adb on the phone itself.

Keep the unit's Android Auto screen closed. Opening it switches the Wi-Fi to the unit's own network and drops the connection.
The unit powers down about 8 seconds after ignition off.

## Shell over USB [unit]

1. In the [factory menu](settings-and-usb.md#factory-menu-unit), tick **"Wired ADB Debug"**.
2. Connect the unit's OTG USB port to a computer with a USB-A male-to-male cable.
3. `adb devices` should list it (USB ID `18d1:d002`). Then `adb -d shell` gives root, with no prompt.

- It doesn't need Wi-Fi, so it also works while wireless Android Auto is connected. We got about 4.5 MB/s.
- The setting is saved. **That port reads no USB sticks until you untick the box.** The open Wi-Fi port 5555 stays open too.
- We haven't measured whether the unit also puts 5 V on that port. With the cable's 5 V contact taped over, ours did not connect; with the
  tape off it did. The tape may have covered a data contact too, so this doesn't prove 5 V is needed.

## What the shell can do [unit]

The shell is minimal: `cat` and `cp` work; `dd`, `grep`, `base64`, `nc`, `id` and `uname` are missing.

`adb exec-out` returns nothing on this unit; use `adb pull`.

## Back up the flash [unit]

Partitions are `/dev/mtd/mtdN`; use the read-only versions ending in `ro`. mtd6 is empty.

**Over USB**, `adb pull` reads them directly:

```sh
for pass in a b; do
  mkdir -p $pass
  for i in 0 1 2 3 4 5; do adb -d pull /dev/mtd/mtd${i}ro $pass/mtd$i.img; done
done
```

**Over Wi-Fi**, we copied each one to the unit's RAM first:

```sh
U=<unit-ip>:5555
for pass in a b; do
  mkdir -p $pass
  for i in 0 1 2 3 4 5; do
    adb -s $U shell "cat /dev/mtd/mtd${i}ro > /tmp/m$i"
    adb -s $U pull /tmp/m$i $pass/mtd$i.img
    adb -s $U shell "rm -f /tmp/m$i"
  done
done
```

**Then compare the two reads and join them:**

```sh
for i in 0 1 2 3 4 5; do cmp a/mtd$i.img b/mtd$i.img && echo "mtd$i ok"; done
cat a/mtd0.img a/mtd1.img a/mtd2.img a/mtd3.img a/mtd4.img a/mtd5.img > full.img
```

`full.img` should be exactly 33,554,432 bytes. If two reads differ, read again before trusting either. mtd5 holds live settings and
can differ between reads if the unit saved something.

We ran these same read and pull steps one partition at a time; the loops above are tidied versions.

**Keep the backup private.** mtd5 holds Bluetooth, licence and CarPlay data for your unit.

## Look inside

```sh
unsquashfs -d res a/mtd2.img       # pictures, layouts, text, GUI library
unsquashfs -d config a/mtd3.img    # codecs, Wi-Fi driver
```

mtd5 is JFFS2 (for example `jefferson`). The base system is a compressed archive inside the kernel in mtd1.

## Other ways in, not tried

- **USB adb without the factory menu [code]:** an empty `ksw_debug.txt` on a stick should switch on the same setting as "Wired ADB Debug".
- **Serial console [code]:** UART2 on pins PC0/PC1, 115200 baud, **3.3 V only**. Possibly the J2 pads on the [mainboard](mainboard.md)
  **[guess]**.
- **Allwinner FEL mode or a clip on the flash chip:** documented for the T113 in general, not tried on this unit.
