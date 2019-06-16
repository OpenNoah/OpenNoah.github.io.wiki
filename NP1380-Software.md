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
upgrade.bin extraction | Partially working | Able to segment sections, not yet able to extract ubifs images.
upgrade.bin creation | Partially working | Able to generate upgrade.bin by using a previously leaked program, but ubifs checksum is incorrect. Structure of upgrade.bin is known, apart from checksum algorithms.
Customise upgrade | Working | By modifying initramfs packed in the upgrade kernel.