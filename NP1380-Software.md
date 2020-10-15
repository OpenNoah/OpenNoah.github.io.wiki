# Open source base system
Package | Progress | Comment
----|----|----
U-Boot | Planned |
kernel | Experimental | From mainline stable
busybox | Working | [Debian 1:1.22.0-9+deb8u1](https://packages.debian.org/source/jessie/busybox)

# The new kernel
Kernel version 4.10.8 [g27e35719](https://github.com/OpenNoah/linux-new/tree/27e35719)
```
ARCH=mips make noah_np1380_defconfig
ARCH=mips make -j8 uImage "KCFLAGS=-Wno-attribute-alias"
```

Driver | Status
----|----
ADC | OK
Battery | Conflict with MMC
Touchscreen | TSLIB OK, DMA unavailable
UART | OK
OHCI (USB host) | Untested
MUSB (USB device) | OK, DMA unavailable
USB gadgets | g_ether: OK
MMC/SD | OK, hotplug does not work
NAND/MTD/UBI | OK, compatible
Framebuffer (LCD) | OK
LCD backlight | Fail
Audio | Unknown
Keypad | Unknown
CPU power management | Unknown
cpufreqd | Not exist

# Reverse engineering upgrade.bin
Package | Progress | Comment
----|----|----
upgrade.bin extraction | Partially working | Can extract sections, can extract ubifs images.
upgrade.bin creation | Partially working | Can generate upgrade.bin, but no checksum support.
Customised upgrade | Working | By modifying initramfs packed in the upgrade kernel.

# Extract ubifs images

1. Use the rough unubirefimg code I reversed from ubirefimg to convert binary sections back to ubifs images

```unubirefimg rootfs.bin rootfs.img```

https://github.com/OpenNoah/mtd-utils/blob/master/ubi-utils/new-utils/src/unubirefimg.c

2. Use ubidump to extract files from ubifs images

```sudo python ./ubidump.py --savedir rootfs -p rootfs.img```

https://github.com/nlitsme/ubidump
